---
tags: [tokyo-blue/devstack, testing, ci]
created: 2026-12-10
---
# 18 — Testing Avanzado y CI/CD

> [!abstract] Base: [09 - Testing](<09 - Testing.md>). Aquí: factories, mocks, cobertura,
> Page Objects de Playwright y un pipeline CI serio (con caché y Docker).

## Factories de test (datos sin pelear con la DB)
```ts
// test/factories.ts
import { db } from "../apps/api/src/lib/db"

let seq = 0
export async function createTestUser(overrides: Partial<{ email: string; name: string }> = {}) {
  seq += 1
  return db.user.create({
    data: {
      email: overrides.email ?? `test-${Date.now()}-${seq}@tokyo.local`,
      name: overrides.name ?? "Test User",
      passwordHash: await Bun.password.hash("password123"),
    },
  })
}
```
- Emails únicos por corrida → tests paralelos no chocan entre sí.
- En `beforeEach` limpia solo lo que tu suite creó (o trunca todo en suites chicas).

## Mockear dependencias externas (módulos, no la DB)
En integración con Prisma **no** mockees la DB: usa la DB de test real ([09 - Testing](<09 - Testing.md>)).
Mockea lo *externo* (email, APIs de terceros) con `mock.module` de Bun, **antes** de importar la ruta:
```ts
import { mock, test, expect } from "bun:test"

const sent: string[] = []
mock.module("../apps/api/src/lib/email", () => ({
  sendMail: async (to: string) => { sent.push(to); return { ok: true } },
}))

const { app } = await import("../apps/api/src/index")  // import dinámico DESPUÉS del mock
test("registro envía correo de bienvenida (mock)", async () => {
  await app.handle(new Request("http://localhost/auth/register", { /* ... */ }))
  expect(sent.length).toBe(1)
})
```

## Cobertura sin herramientas extra
```bash
bun test --coverage            # tabla de cobertura en consola (Bun 1.2+)
bun test --coverage --coverage-reporter=text   # según versión: text/lcov disponibles en tu Bun
```
Úsalo como *señal* (¿qué rutas jamás se ejecutaron?) más que como número sagrado de “90%”.

## Playwright con Page Objects (E2E mantenible)
```bash
bun add -d @playwright/test
bunx playwright install chromium
```
```ts
// e2e/pages/LoginPage.ts
import type { Page } from "@playwright/test"
export class LoginPage {
  constructor(private page: Page) {}
  async goto() { await this.page.goto("/login") }
  async login(email: string, password: string) {
    await this.page.getByLabel("Email").fill(email)
    await this.page.getByLabel("Contraseña").fill(password)
    await this.page.getByRole("button", { name: "Entrar" }).click()
  }
}
```
El test queda de 3 líneas y el Page Object absorbe los cambios de UI.

## CI/CD avanzado (GitHub Actions)
- **Caché de Bun:** `actions/cache` sobre `~/.bun/install/cache` con key = hash del lockfile → `bun install` pasa de minutos a segundos tras el primer run.
- **Cancela corridas viejas:** `concurrency: { group: ci-${{ github.ref }}, cancel-in-progress: true }` (ahorra minutos en PRs con pushes seguidos).
- **Path filters:** si solo tocaste `apps/web`, salta el job de API (y al revés) con `paths:` en el trigger.
- **Docker a GHCR** al mergear a `main`/tags:
```yaml
# jobs.docker (resumen)
permissions: { contents: read, packages: write }
steps:
  - uses: actions/checkout@v4
  - uses: docker/login-action@v3
    with: { registry: ghcr.io, username: "${{ github.actor }}", password: "${{ secrets.GITHUB_TOKEN }}" }
  - uses: docker/build-push-action@v6
    with: { context: ., push: true, tags: "ghcr.io/${{ github.repository }}-api:latest" }
```
- **Deploy simple y honesto:** job por SSH que hace `docker compose pull && docker compose up -d` en tu VPS/túnel — sin Kubernetes hasta que el tráfico lo pida.

## El pipeline mínimo que recomiendo (en este orden)
1. `bun install --frozen-lockfile`
2. `bunx prisma db push` contra Mongo de CI (servicio `mongo:7`)
3. `bunx tsc --noEmit` (por app)
4. `bun test`
5. Build Docker (solo en `main`) → push a GHCR
6. (Opcional) Playwright en corrida nocturna o tras el build, no en cada push

Siguiente → [19 - Observabilidad y Operaciones](<19 - Observabilidad y Operaciones.md>)
