---
tags: [tokyo-blue/devstack, testing]
created: 2026-12-10
---
# 09 — Testing (Bun test + Elysia + Prisma + Playwright)

> [!abstract] Pirámide práctica del stack
> Muchos unitarios rápidos, bastantes de integración contra la API real
> (`app.handle`, sin red) y pocos E2E de navegador que prueban el flujo estrella.

## 1) Unitarios con `bun:test`
```bash
bun test                 # todo
bun test src/auth.test.ts
bun test -t "login"      # por nombre
bun test --watch
```
```ts
import { describe, expect, test } from "bun:test"
import { hashPassword, verifyPassword } from "./passwords"

describe("passwords", () => {
  test("verifica lo que hashea", async () => {
    const hash = await hashPassword("secreto123")
    expect(await verifyPassword("secreto123", hash)).toBe(true)
    expect(await verifyPassword("mal", hash)).toBe(false)
  })
})
```

## 2) Integración API con `app.handle` (sin levantar puerto)
La ventaja de Elysia: inyectas `Request` en memoria. Rápido y determinista.
```ts
import { describe, expect, test, beforeEach } from "bun:test"
import { app } from "./index"
import { db } from "./lib/db"

beforeEach(async () => {           // DB de test separada (ver abajo)
  await db.post.deleteMany()
  await db.user.deleteMany()
})

test("registro + login + /me", async () => {
  const reg = await app.handle(new Request("http://localhost/auth/register", {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({ email: "a@b.com", name: "Ana", password: "password123" }),
  }))
  expect(reg.status).toBe(200)

  const login = await app.handle(new Request("http://localhost/auth/login", {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({ email: "a@b.com", password: "password123" }),
  }))
  expect(login.status).toBe(200)
  const cookie = login.headers.get("set-cookie") ?? ""
  const me = await app.handle(new Request("http://localhost/auth/me", {
    headers: { cookie },
  }))
  expect(me.status).toBe(200)
})
```

## 3) Base de datos de test aislada (la clave con Prisma+Mongo)
```ts
// test/preload.ts — bunfig.toml: [test] preload = ["./test/preload.ts"]
process.env.DATABASE_URL ??= "mongodb://tokyo:tokyo123@localhost:27017/tokyo-app-test?authSource=admin"
```
```toml
# bunfig.toml
[test]
preload = ["./test/preload.ts"]
```
- Crea la DB `tokyo-app-test` con `bunx prisma db push` apuntando a esa URI.
- Limpia en `beforeEach` (`deleteMany`) — nunca contra la DB de desarrollo.
- GitHub Actions levanta un servicio `mongo:7`; ver [10 - Despliegue y DevOps](<10 - Despliegue y DevOps.md>).

> [!warning] Orden de imports = orden de muerte
> El preload corre **antes** de importar `src/lib/db.ts`. Si importas Prisma
> en tu archivo de test antes del preload, tomará la URI de desarrollo.

## 4) Qué testear de cada capa
| Capa | Teclea | Ejemplo |
|---|---|---|
| Utilidades puras | unitario | `hashPassword`, `publicUser`, paginación |
| Rutas Elysia | integración `app.handle` | registro/login/CRUD + 401 sin sesión + 422 validación |
| Prisma | integración con DB test | filtros, `@unique`, relaciones |
| Front | unitario de hooks/componentes | `render` de Testing Library si lo instalas |
| Flujo completo | E2E Playwright | login → crear → ver en lista |

## 5) E2E con Playwright (cuando ya hay front)
```bash
bun add -d @playwright/test
bunx playwright install chromium
```
```ts
// e2e/login.spec.ts
import { test, expect } from "@playwright/test"

test("login y entrar al dashboard", async ({ page }) => {
  await page.goto("/login")
  await page.getByLabel("Email").fill("admin@tokyo.local")
  await page.getByLabel("Contraseña").fill("password123")
  await page.getByRole("button", { name: "Entrar" }).click()
  await expect(page.getByRole("heading", { name: /dashboard/i })).toBeVisible()
})
```
```bash
bunx playwright test          # headless (CI)
bunx playwright test --ui     # interactivo (dev)
```

## Errores típicos de testing
- **El test pasa a mano y falla en CI:** casi siempre es la DB de test no levantada o `.env` distinto. Revisa [10 - Despliegue y DevOps](<10 - Despliegue y DevOps.md>) → CI.
- **Datos que quedan entre tests:** falta el `deleteMany` del `beforeEach`.
- **Flaky por orden:** tus tests dependen de datos creados por otro test. Cada test crea lo suyo.
- **Timeouts en login:** `Bun.password.verify` (argon2) es lento a propósito; en tests usa un hash pre-generado barato o sube el timeout del test.

Siguiente → [10 - Despliegue y DevOps](<10 - Despliegue y DevOps.md>)
