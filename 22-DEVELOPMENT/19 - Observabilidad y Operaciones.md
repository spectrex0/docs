---
tags: [tokyo-blue/devstack, observabilidad, operaciones]
created: 2026-12-10
---
# 19 — Observabilidad y operaciones

> [!abstract] Saber qué pasa sin adivinar
> Logs estructurados con request-id, errores capturados, health/readiness,
> métricas mínimas y apagado limpio. Lo básico para operar sin miedo.

## Logs estructurados con pino (+ request id en cada request)
```bash
bun add pino
bun add -d pino-pretty      # solo dev: logs legibles con color
```
```ts
// apps/api/src/lib/logger.ts
import pino from "pino"
export const logger = pino({ level: process.env.LOG_LEVEL ?? "info" })
```
```ts
// en el index de la app (antes de las rutas)
.onRequest(({ request, set }) => {
  set.headers = {
    ...set.headers,
    "x-request-id": request.headers.get("x-request-id") ?? crypto.randomUUID(),
  }
})
.onAfterResponse(({ request, set }) => {
  logger.info({
    method: request.method,
    path: new URL(request.url).pathname,
    status: set.status ?? 200,
    reqId: set.headers["x-request-id"],
  }, "req")
})
.onError(({ error }) => {
  logger.error(error)
  // Sentry.captureException(error)   ← si lo tienes montado (abajo)
  return { status: 500, message: "error interno" }
})
```
En desarrollo: `LOG_LEVEL=debug` para verlo todo. En producción, JSON a stdout
y que Docker/journal lo recoja — con límite de tamaño en compose:
`logging: { driver: json-file, options: { max-size: "10m", "max-file": "3" } }`.

> [!warning] Jamás loguees secretos
> Ni passwords, ni tokens completos, ni `passwordHash`. Si un log pudiera
> pegarse en un ticket, debe poder pegarse sin avergonzarte.

## Health vs Ready (las dos sondas que necesita cualquier hosting/pinger)
```ts
.get("/health", () => ({ ok: true, uptime: process.uptime() }))
.get("/ready", async () => {
  try {
    await db.$runCommandRaw({ ping: 1 })     // ¿Mongo responde?
    return { ok: true, db: "up" }
  } catch {
    return { status: 503, ok: false, db: "down" }
  }
})
```
- `/health` = el proceso vive (para UptimeRobot de [13 - Servicios Gratis sin Tarjeta](<13 - Servicios Gratis sin Tarjeta.md>)).
- `/ready` = dependencias sanas (para no recibir tráfico sin DB; úsalo en el cambio azul/verde de [18 - CICD y Entornos](<18 - CICD y Entornos.md>)).

## Métricas mínimas en formato Prometheus (sin librería)
```ts
let counter = 0
.get("/metrics", ({ set }) => {
  set.headers = { "content-type": "text/plain; version=0.0.4" }
  return [
    "# HELP http_requests_total Total requests",
    "# TYPE http_requests_total counter",
    `http_requests_total{route="all"} ${counter}`,
  ].join("\n")
})
// y en onAfterResponse: counter++
```
> [!warning] Alcance
> Contadores en memoria se reinician al reiniciar y no se comparten entre
> réplicas. Para producción multiproc eso pide Prometheus/OTel de verdad;
> para una API de una instancia, esto orienta (¿sube el tráfico? ¿tras qué deploy?).

## Sentry (errores con contexto, plan free)
```ts
import * as Sentry from "@sentry/bun"   // si tu versión no lo trae, @sentry/node funciona en Bun en la práctica
Sentry.init({ dsn: process.env.SENTRY_DSN })
// en tu onError global: Sentry.captureException(error) antes de responder 500
```
Sin `SENTRY_DSN` en dev, que no truene: inicializa solo si existe la variable.

## Apagado limpio (SIGTERM en Docker/CI)
```ts
const app = new Elysia(/* ... */).listen(3001)
for (const sig of ["SIGTERM", "SIGINT"] as const) {
  process.on(sig, async () => {
    await app.server?.stop()
    await db.$disconnect()
    process.exit(0)
  })
}
```
Con esto, `docker compose down` y los deploys no cortan requests a medias ni dejan conexiones colgando.

## Rutina semanal (5 min)
```bash
bunx tsc --noEmit && bun test              # ¿sigue verde?
bun outdated                                # ¿qué envejeció esta semana?
docker compose logs --tail=100 api          # ¿errores nuevos?
mongodump --uri="$DATABASE_URL_MONGO" --out=./backups/semanal   # backup antes de tocar schema
```

Siguiente → [20 - Producto Real Uploads Email y Versionado](<20 - Producto Real Uploads Email y Versionado.md>)
