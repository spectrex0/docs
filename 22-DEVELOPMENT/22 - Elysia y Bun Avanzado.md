---
tags: [tokyo-blue/devstack, elysia, bun]
created: 2026-12-10
---
# 22 — Elysia y Bun avanzado

> [!abstract] Más allá del CRUD
> Plugins propios reutilizables, contexto derivado con `.derive`/`.resolve`,
> WS con salas, uploads desde el cliente tipado y APIs nativas de Bun
> (`Bun.spawn`, `bun:sqlite`) para cuando el framework no basta.

## Tu propio plugin reutilizable (la forma pro de Elysia)
```ts
// src/plugins/requestLogger.ts
import { Elysia } from "elysia"
import { logger } from "../lib/logger"

export const requestLogger = () =>
  new Elysia({ name: "request-logger" })
    .onAfterResponse(({ request, set }) => {
      logger.info({
        method: request.method,
        path: new URL(request.url).pathname,
        status: set.status ?? 200,
        reqId: set.headers["x-request-id"],
      }, "req")
    })

// uso: una línea y tipado en todas las rutas
export const app = new Elysia().use(requestLogger()).use(usersRoutes)
```

## `.derive` vs `.resolve` (contexto sin repetir auth en cada ruta)
```ts
// .derive: síncrono/rápido, corre SIEMPRE (útil para requestId, flags)
// .resolve: asíncrono, puede CORTAR con respuesta (ideal para cargar usuario y frenar 401)
const authContext = new Elysia({ name: "auth-context" })
  .use(jwt({ name: "jwt", secret: env.JWT_SECRET }))
  .use(cookie())
  .resolve(async ({ jwt, cookie, set }) => {
    const payload = await jwt.verify(cookie.auth.value)
    if (!payload) { set.status = 401; return { user: null } }
    const user = await db.user.findUnique({ where: { id: String(payload.sub) } })
    return { user }                       // ← queda tipado como ctx.user en las rutas que lo usen
  })
```
> [!tip]
> Si devuelves `user: null` tras setear 401 en un `.resolve`, Elysia corta la
> cadena: el handler *no* se ejecuta. Verifica que tu versión se comporte así
> con un test de integración ([09 - Testing](<09 - Testing.md>)).

## WebSocket con salas (pub/sub simple dentro de Elysia)
```ts
const rooms = new Map<string, Set<WS>>()
type WS = { send: (m: string) => void; data: { room?: string } }

new Elysia()
  .ws("/rooms/:room", {
    open(ws) {
      const room = ws.data.room ?? "general"
      const set = rooms.get(room) ?? new Set()
      set.add(ws); rooms.set(room, set)
      ws.subscribe(room)
    },
    message(ws, message) {
      // publicar a la sala sin conocer sockets: usa el publish del server
      ws.publish(ws.data.room ?? "general", String(message))
    },
    close(ws) { rooms.get(ws.data.room ?? "general")?.delete(ws) },
  })
```
Cliente desde el front con Treaty: suscríbete al endpoint WS que definas y
escucha `message`; en móvil/Bun el mismo patrón sirve con el `WebSocket` global.

## Uploads desde el cliente tipado (Eden + FormData)
```ts
// back: body con t.File() (ver [[20 - Producto Real Uploads Email y Versionado]])
// front:
const file = inputEl.files[0]!
const fd = new FormData()
fd.append("file", file)
const { data, error } = await api.upload.post(fd)   // Treaty manda multipart solo
```

## Bun.spawn: subprocesos sin exec crudo
```ts
const proc = Bun.spawn(["git", "status", "--porcelain"], { cwd: projectDir })
const out = await new Response(proc.stdout).text()

const proc2 = Bun.spawn(["ffmpeg", "-version"], { stdout: "pipe", stderr: "pipe" })
await proc2.exited
if (proc2.exitCode !== 0) throw new Error(await new Response(proc2.stderr).text())
```
Útil para: correr `mongodump`, `git`, ffmpeg, o binarios de nicho desde tu API
— siempre con array de args (nunca string concatenado: eso es inyección de comandos).

## `bun:sqlite`: SQL embebido cero-infra
```ts
import { Database } from "bun:sqlite"
const dbSql = new Database("local.db", { create: true })
dbSql.query("CREATE TABLE IF NOT EXISTS flags (k TEXT PRIMARY KEY, v INTEGER)").run()
const get = dbSql.query("SELECT v FROM flags WHERE k = ?")
get.get("feature-x")   // tipado flojo: castea/valida al leer

// transacción idiomática de bun:sqlite:
dbSql.transaction((uid: string) => {
  dbSql.query("INSERT INTO events (user_id) VALUES (?)").run(uid)
})("user-123")
```
Brilla para: caché local, feature flags simples, colas de una sola máquina, dev sin Docker.

## Cuándo bajar a `Bun.serve` directo
Quédate en Elysia salvo que necesites: HTTP/2 propio, rutas WebSocket crudas
de bajo nivel o servir estáticos gigantes sin pasar por el framework.
Elysia *es* Bun.serve con tipos — no pelees con él sin motivo.

Siguiente → [23 - Frontend Avanzado](<23 - Frontend Avanzado.md>)
