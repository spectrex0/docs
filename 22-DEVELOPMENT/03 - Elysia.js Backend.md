---
tags: [tokyo-blue/devstack, elysia, backend]
created: 2026-12-10
---
# 03 — Elysia.js (backend sobre Bun)

> [!info] Qué es
> Framework **sobre `Bun.serve`**: rutas tipadas de punta a punta con Eden,
> validación integrada, plugins estilo middleware y arranque casi instantáneo.
> Si el front está en el mismo monorepo TypeScript, Eden elimina el cliente
> HTTP manual (ver [06 - Full-Stack Elysia Eden Prisma](<06 - Full-Stack Elysia Eden Prisma.md>)).

## Arranque mínimo
```bash
bun create elysia ./api    # plantilla oficial
cd api
bun run dev                # bun --hot src/index.ts
```
```ts
// src/index.ts
import { Elysia } from "elysia"

export const app = new Elysia()
  .get("/", () => "Hola TOKYO BLUE")
  .get("/ping", () => ({ ok: true, ts: Date.now() }))
  .listen(3000)

console.log(`API en http://localhost:${app.server?.port}`)
```

## Rutas, params, query y body tipados
```ts
const app = new Elysia()
  .get("/users/:id", ({ params }) => {
    const user = findUser(params.id)          // params.id: string (inferido)
    return user ?? { status: 404, error: "no existe" }
  })
  .get("/search", ({ query }) => searchUsers(query.q, Number(query.page ?? 1)))
  .post("/users", ({ body }) => createUser(body), {
    body: CreateUserSchema,                   // Zod (Standard Schema) o t.Object(...)
  })
```

## Validación: dos estilos (elige uno por proyecto)
```ts
import { t } from "elysia"                    // TypeBox integrada (sin dep extra)
.post("/login", handler, {
  body: t.Object({ email: t.String({ format: "email" }), password: t.String({ minLength: 8 }) }),
  response: { 200: t.Object({ token: t.String() }), 401: t.Object({ message: t.String() }) },
})
// — o con Zod compartido front/back:
import { CreateUserSchema } from "@shared/schemas"
.post("/users", handler, { body: CreateUserSchema })
```
> [!tip]
> Con Zod en el back + front reutilizas el *mismo* schema: [02 - TypeScript Esencial](<02 - TypeScript Esencial.md>) §5.

## Plugins que usarás siempre
```bash
bun add @elysiajs/cors @elysiajs/jwt @elysiajs/cookie
bun add @elysiajs/swagger        # docs /swagger (en versiones nuevas: @elysiajs/openapi)
bun add @elysiajs/bearer         # auth por header Authorization: Bearer...
bun add @elysiajs/rate-limit     # contra brute-force en /login
```
```ts
import cors from "@elysiajs/cors"
import { jwt } from "@elysiajs/jwt"
import { cookie } from "@elysiajs/cookie"

export const app = new Elysia()
  .use(cors({ origin: ["http://localhost:5173"], credentials: true }))
  .use(jwt({ name: "jwt", secret: process.env.JWT_SECRET!, exp: "7d" }))
  .use(cookie())
  // rutas donde `jwt` y `cookie` ya vienen tipados en el contexto { jwt, cookie }
```

## Auth JWT con cookie httpOnly (patrón recomendado)
```ts
.post("/login", async ({ body, jwt, cookie }) => {
  const user = await verifyUser(body.email, body.password)   // tu lógica + Bun.password.verify
  if (!user) return { status: 401, message: "credenciales invalidas" }
  const token = await jwt.sign({ sub: user.id, email: user.email })
  cookie.auth.set({ value: token, httpOnly: true, path: "/", maxAge: 7 * 86400, sameSite: "lax" })
  return { ok: true, user: publicUser(user) }
}, { body: LoginSchema })

// Ruta protegida: hook onBeforeHandle que corta si no hay sesión
const requireAuth = new Elysia({ name: "require-auth" })
  .use(jwt({ name: "jwt", secret: process.env.JWT_SECRET! }))
  .use(cookie())
  .onBeforeHandle(async ({ jwt, cookie }) => {
    const payload = await jwt.verify(cookie.auth.value)
    if (!payload) return { status: 401, message: "sin sesion" }
  })

export const protectedRoutes = new Elysia()
  .use(requireAuth)
  .get("/me", ({ ... }) => /* tu perfil */)
```

## Organización por features (guards locales)
```ts
// src/modules/users/index.ts
export const users = new Elysia({ prefix: "/users" })
  .get("/", listUsers)
  .get("/:id", getUser)
  .post("/", createUser, { body: CreateUserSchema })

// src/index.ts
export const app = new Elysia().use(users).use(posts).use(auth)
export type App = typeof app        // ← Eden consume ESTE tipo en el front
```
> [!warning] Singleton obligatorio
> Exporta **una sola** instancia `app` y deriva `type App = typeof app`.
> Si creas dos instancias, Eden pierde tipos y te vuelves loco.

## WebSocket nativo de Elysia
```ts
new Elysia()
  .ws("/ws", {
    open(ws) { ws.send("conectado") },
    message(ws, message) { ws.send(`eco: ${message}`) },
  })
```

## Subida de archivos
```ts
.post("/upload", ({ body }) => saveFile(body.file), {
  body: t.Object({ file: t.File() }),
})
// body.file es un File de Bun: await Bun.write(`uploads/${body.file.name}`, body.file)
```

## Manejo de errores consistente
```ts
new Elysia()
  .onError(({ code, error }) => {
    if (code === "VALIDATION") return { status: 422, error: "datos invalidos" }
    console.error(error)
    return { status: 500, error: "error interno" }
  })
```

## Tests sin levantar red (ideal con Bun test)
```ts
import { describe, expect, test } from "bun:test"
import { app } from "./index"

test("GET /ping responde ok", async () => {
  const res = await app.handle(new Request("http://localhost/ping"))
  expect(res.status).toBe(200)
  expect(await res.json()).toMatchObject({ ok: true })
})
```
`bun test` → [01 - Bun Runtime](<01 - Bun Runtime.md>).

## Trucos de Elysia
- `.group("/api", (app) => app.get(...))` para agrupar sin módulo aparte.
- Macros/guards con nombre (`new Elysia({ name: "auth" })`) para reutilizar auth sin repetir `.use()` con tipos rotos.
- `detail({ tags: ["Users"], summary: "…" })` en la ruta mejora el Swagger/OpenAPI gratis.
- En producción: `bun build --compile src/index.ts --outfile server` — un binario.
- `Bun.serve` sigue debajo: si necesitas escapes raros (HTTP/2, TLS propio), Elysia acepta opciones de server al instanciar.

Base de datos a continuación → [04 - MongoDB y Prisma](<04 - MongoDB y Prisma.md>) · Todo junto → [06 - Full-Stack Elysia Eden Prisma](<06 - Full-Stack Elysia Eden Prisma.md>)
