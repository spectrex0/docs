---
tags: [tokyo-blue/devstack, testing, calidad]
created: 2026-12-10
---
# 25 — Testing avanzado y calidad

> [!abstract] Después de la base de [09 - Testing](<09 - Testing.md>)
> Contratos de tipos que se rompen en compilación, property-based testing,
> carga con k6, regresión visual + accesibilidad con Playwright/Axe y cobertura como señal (no como fetiche).

## 1) Type-tests: que `tsc` pelee por ti en CI
Los tests de *tipos* no corren: se verifican en el paso `bunx tsc --noEmit`:
```ts
// types.contract.test.ts  (se ejecuta en CI vía tsc, no vía bun test)
import { treaty } from "@elysiajs/eden"
import type { App } from "./index"

type Expect<T extends true> = T
type Equal<A, B> = (<T>() => T extends A ? 1 : 2) extends (<T>() => T extends B ? 1 : 2) ? true : false

const client = treaty<App>("http://localhost:3000")
type _loginResponseIsStrict = Expect<Equal<
  Awaited<ReturnType<typeof client.auth.login.post>>["data"],
  { id: string; email: string } | null
>>
// y con expectTypeOf de bun:test (chequea en runtime de tipos):
import { expectTypeOf, test } from "bun:test"
test("contrato /auth/me", () => {
  expectTypeOf(client.auth.me.get).toBeFunction()
})
```
Si el back cambia un campo, **falla el typecheck del front** antes que un usuario en producción.

## 2) Property-based testing con fast-check (caza casos raros)
```bash
bun add -d fast-check
```
```ts
import fc from "fast-check"
import { test, expect } from "bun:test"
import { encodeCursor, decodeCursor } from "./pagination"

test("cursor round-trip para cualquier id", () => {
  fc.assert(fc.property(fc.string(), (s) => decodeCursor(encodeCursor(s)) === s))
})
test("hash nunca devuelve el texto plano", async () => {
  await fc.assertAsync(fc.asyncProperty(fc.string(), async (s) => {
    const h = await Bun.password.hash(s)
    return h !== s && (await Bun.password.verify(s, h))
  }))
})
```
Brilla en: parsers, cursores, validaciones, `publicUser` (nunca filtra `passwordHash`).

## 3) Carga ligera en TypeScript (sin k6: script Bun propio)
```ts
// load/smoke.ts — vuela contra /health y un endpoint con DB
const BASE = process.env.LOAD_BASE ?? "http://localhost:3000"
const VUS = 20
const DURATION_MS = 30_000
let ok = 0
let fail = 0
const t0 = Date.now()

async function worker(): Promise<void> {
  while (Date.now() - t0 < DURATION_MS) {
    try {
      const res = await fetch(`${BASE}/health`)
      if (res.ok) ok++
      else fail++
    } catch {
      fail++
    }
  }
}

await Promise.all(Array.from({ length: VUS }, () => worker()))
const seconds = (Date.now() - t0) / 1000
console.log({ seconds, ok, fail, rps: Math.round((ok + fail) / seconds) })
export {}
```
```bash
bun run load/smoke.ts
```
Complemento rápido sin escribir código: `autocannon` por CLI (ya en [17 - Rendimiento y Escalado](<17 - Rendimiento y Escalado.md>)).

## 4) Regresión visual + accesibilidad con Playwright
```bash
bun add -d @axe-core/playwright
```
```ts
import AxeBuilder from "@axe-core/playwright"

test("dashboard sin violaciones a11y ni cambios visuales", async ({ page }) => {
  await page.goto("/dashboard")
  const a11y = await new AxeBuilder({ page }).analyze()
  expect(a11y.violations).toEqual([])
  await expect(page).toHaveScreenshot("dashboard.png")
})
```
- La primera corrida *crea* los snapshots; commitea `__snapshots__/` y que CI compare contra ellos.
- Si un snapshot cambia, el diff en CI te dice si fue intencional o un accidente visual.

## 5) Cobertura como señal, no como número sagrado
```bash
bun test --coverage    # tabla líneas/funciones por archivo (Bun 1.2+)
```
Úsala para encontrar *rutas jamás ejecutadas* en tests, no para perseguir un 90% cosmético.
En CI, sube el reporte como artefacto (`actions/upload-artifact`) solo si tu versión de Bun genera `coverage/` (lcov/json según `--coverage-reporter`).

## Orden sensato de adopción
1. Type-tests + `tsc --noEmit` en CI (gratis, cacha roturas de contrato).
2. Property-based en 2-3 utilidades críticas (cursor, hash, sanitizers).
3. Axe en la ruta principal (login/dashboard) una vez por release.
4. k6 antes de eventos/demos con tráfico.

Siguiente → [26 - Proyecto Guiado Capstone](<26 - Proyecto Guiado Capstone.md>)
