---
tags: [tokyo-blue/devstack, mongodb, jobs, observabilidad, tmux]
created: 2026-12-10
---
# 14 — Mongo avanzado, jobs, observabilidad y workflow tmux

> [!abstract] Lo que quedó fuera de las notas anteriores
> Agregaciones e índices en serio, transacciones (con su letra pequeña),
> colas/cron sin humo, logs/errores, un layout tmux para dev diario
> y checklist de accesibilidad/rendimiento front.

## Agregaciones: cuando `findMany` no alcanza
```ts
// Prisma: db.$runCommandRaw — el pipeline va como objetos TS planos
const pipeline = [
  { $match: { published: true } },
  { $lookup: { from: "users", localField: "authorId", foreignField: "_id", as: "author" } },
  { $unwind: "$author" },
  { $group: { _id: "$authorId", totalPosts: { $sum: 1 }, titles: { $push: "$title" } } },
  { $sort: { totalPosts: -1 } },
  { $limit: 10 },
]
const res = await db.$runCommandRaw({ aggregate: "posts", pipeline, cursor: {} })
```
- **Regla ESR para índices:** *Equality → Sort → Range* en ese orden
  (ej. `{ status: 1, createdAt: -1 }` para “publicados recientes”).
- En Prisma: `@@index([status, createdAt(sort: Desc)])` en el schema (luego `db push`).

## Transacciones: la letra pequeña de Mongo
- Multi-documento ACID **exige replica set**. Atlas ya lo es ✅; un
  `mongo:7` de Docker *de un solo nodo* **no** puede hacerlas ❌.
- En local, levanta Mongo como replica set de 1 nodo si las necesitas:
  `docker run --name mongo-rs mongo:7 --replSet rs0` + `mongosh --eval 'rs.initiate()'`.
- Con Prisma: `await db.$transaction([...])` secuencial/simple es lo más
  tolerado en Mongo; transacciones interactivas según versión/conector.
  **Regla práctica:** diseña para no necesitarlas (embebe lo que nace junto,
  [04 - MongoDB y Prisma](<04 - MongoDB y Prisma.md>) → truco de relaciones).

## Jobs y cron sin humo
**Opción cero infra (1 proceso):** cola en memoria + `setInterval`.
```ts
const queue: Array<() => Promise<void>> = []
let busy = false
export function enqueue(job: () => Promise<void>) { queue.push(job); void pump() }
async function pump() {
  if (busy) return
  busy = true
  while (queue.length) { try { await queue.shift()!() } catch (e) { console.error(e) } }
  busy = false
}
// cron casero cada minuto (guarda el último run en DB para no repetir si reinicias)
setInterval(async () => { /* revisa si toca y encola */ }, 60_000)
```
**Opción seria (varias instancias): BullMQ + Redis (Upstash free sirve).**
```bash
bun add bullmq ioredis
```
```ts
import { Queue, Worker } from "bullmq"
const conn = { url: process.env.REDIS_URL! }        // Upstash: rediss://...
export const mailQueue = new Queue("mail", { connection: conn })
await mailQueue.add("welcome", { userId: "123" }, { attempts: 3, backoff: { type: "exponential" } })

new Worker("mail", async (job) => { /* tu envío */ }, { connection: conn })
```
Cron externo gratis: Cloudflare Workers Cron o GitHub Actions `schedule:`
pegando a tu endpoint — ver [13 - Servicios Gratis sin Tarjeta](<13 - Servicios Gratis sin Tarjeta.md>).

## Observabilidad mínima que sí sirve
```bash
bun add pino
bun add -d pino-pretty   # solo dev (logs legibles con color)
```
```ts
// apps/api/src/lib/logger.ts
import pino from "pino"
export const logger = pino({ level: process.env.LOG_LEVEL ?? "info" })

// en el index de Elysia:
.onAfterResponse(({ request, set }) => {
  logger.info({ method: request.method, path: new URL(request.url).pathname, status: set.status ?? 200 }, "req")
})
.onError(({ error }) => { logger.error(error); /* Sentry.captureException(error) */ })
```
- **Sentry (free)**: inicializa al arrancar con tu DSN (`SENTRY_DSN` en env) y
  captura en el `onError` global. En Bun, SDK `@sentry/bun` si tu versión lo trae;
  si no, el genérico de Node funciona en la práctica. (Verifica el paquete vigente en su docs.)
- Regla: jamás loguees passwords, tokens ni `passwordHash`.

## Workflow dev en tmux (hecho para tu setup i3)
```bash
#!/usr/bin/env bash
# dev.sh — una sesion tmux con api + web + logs, lista para saltar con Alt+1..6
tmux new-session -d -s dev -n api -c "$HOME/tokyo-app/apps/api" 'bun --hot src/index.ts'
tmux new-window -t dev -n web -c "$HOME/tokyo-app/apps/web" 'bun run dev'
tmux new-window -t dev -n logs 'docker compose logs -f mongo'
tmux new-window -t dev -n shell -c "$HOME/tokyo-app"
[ -t 0 ] && tmux attach -t dev
```
Pégalo en el script `dev` del root con `bash dev.sh` y muévete con los
`Alt+1..4` que ya tienes en tmux.

## Accesibilidad + rendimiento front (checklist corta)
- Botones/enlaces reales (`<button>`, `<a>`), nunca `<div onClick>` a secas.
- `aria-label` en iconos-botón; foco visible (`focus-visible:` en Tailwind).
- Imágenes: `alt`, `loading="lazy"` si no son el hero, formatos WebP/AVIF.
- Code-splitting por ruta (`React.lazy` / el router) para no cargar todo en el primer paint.
- `bunx lighthouse http://localhost:5173 --view` de vez en cuando: presupuesto sano = LCP < 2.5s en tu LAN.

Volver al índice → [00 - MOC Backend Frontend](<00 - MOC Backend Frontend.md>)
