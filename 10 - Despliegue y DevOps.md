---
tags: [tokyo-blue/devstack, devops, docker, ci]
created: 2026-12-10
---
# 10 — Despliegue y DevOps (Docker, Caddy, CI, backups, env)

> [!abstract] Del "en mi máquina anda" a producción sin dramas
> Tres rutas válidas según el bolsillo: **binario Bun** en un VPS,
> **Docker Compose** con Caddy (HTTPS automático) o **servicios free**
> (la lista completa está en [13 - Servicios Gratis sin Tarjeta](<13 - Servicios Gratis sin Tarjeta.md>)).

## Variables de entorno validadas (falla rápido, no en runtime)
```ts
// apps/api/src/env.ts
import { z } from "zod"

export const env = z.object({
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  PORT: z.coerce.number().int().positive().default(3000),
  NODE_ENV: z.enum(["development", "production", "test"]).default("development"),
}).parse(process.env)   // si falta algo, truena al arrancar con mensaje claro
```
```bash
# .env.example (sí va a git; el .env real NO)
DATABASE_URL=mongodb://tokyo:tokyo123@localhost:27017/tokyo-app?authSource=admin
JWT_SECRET=cambia-esto-por-algo-de-32-o-mas-caracteres
PORT=3000
NODE_ENV=development
```

## Ruta A — Binario único Bun (la más simple)
```bash
bun build --compile apps/api/src/index.ts --outfile server
DATABASE_URL=... JWT_SECRET=... ./server
```
Ideal para un VPS chiquito o para correr la API **desde tu propia laptop**
expuesta con Cloudflare Tunnel (ver [13 - Servicios Gratis sin Tarjeta](<13 - Servicios Gratis sin Tarjeta.md>)).

## Ruta B — Docker Compose con Caddy (HTTPS automático)
```yaml
services:
  mongo:
    image: mongo:7
    restart: unless-stopped
    environment: { MONGO_INITDB_ROOT_USERNAME: tokyo, MONGO_INITDB_ROOT_PASSWORD: "${MONGO_PASSWORD}" }
    volumes: ["mongo-data:/data/db"]
  api:
    build: ./apps/api
    restart: unless-stopped
    environment:
      DATABASE_URL: mongodb://tokyo:${MONGO_PASSWORD}@mongo:27017/tokyo-app?authSource=admin
      JWT_SECRET: ${JWT_SECRET:?falta-en-env}
    depends_on: [mongo]
  caddy:
    image: caddy:2
    ports: ["80:80", "443:443"]
    volumes: ["./Caddyfile:/etc/caddy/Caddyfile:ro", "caddy-data:/data"]
    depends_on: [api]
volumes: { mongo-data: {}, caddy-data: {} }
```
```text
# Caddyfile
api.tudominio.com {
    reverse_proxy api:3000
}
registro.tudominio.com {
    handle_path /* {
        root * /srv
        file_server
    }
}
```
Caddy obtiene y renueva Let's Encrypt solo. Sin dominio: usa la Ruta A + Tunnel.

```dockerfile
# apps/api/Dockerfile (multi-stage, imagen slim de Bun)
FROM oven/bun:1-slim AS deps
WORKDIR /app
COPY package.json bun.lockb* ./
COPY apps/api/package.json apps/api/
COPY packages/shared/package.json packages/shared/
RUN bun install --frozen-lockfile || bun install
FROM oven/bun:1-slim
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN bunx prisma generate --schema apps/api/prisma/schema.prisma
EXPOSE 3000
CMD ["bun", "run", "apps/api/src/index.ts"]
```

## CI con GitHub Actions (typecheck + test + build)
```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    services:
      mongo:
        image: mongo:7
        ports: ["27017:27017"]
        env: { MONGO_INITDB_ROOT_USERNAME: tokyo, MONGO_INITDB_ROOT_PASSWORD: tokyo123 }
    env:
      DATABASE_URL: mongodb://tokyo:tokyo123@localhost:27017/tokyo-app-test?authSource=admin
      JWT_SECRET: ci-secret-de-prueba-32-caracteres-ok
    steps:
      - uses: actions/checkout@v4
      - uses: oven-sh/setup-bun@v2
      - run: bun install --frozen-lockfile
      - run: bunx prisma db push --schema apps/api/prisma/schema.prisma
      - run: bunx tsc --noEmit
      - run: bun test
```
> [!tip] Conejos gratis de CI
> En repos públicos los minutos de Actions son gratis; en privados hay una cuota mensual
> (cuentas personales) — suficiente para typecheck+test+build de un proyecto chico.

## Backups de Mongo (hazlos antes de necesitarlos)
```bash
# Backup
mongodump --uri="mongodb://tokyo:***@localhost:27017/tokyo-app?authSource=admin" \
  --out=./backups/2026-12-10

# Restore (¡borra lo que haya en esa DB destino con --drop!)
mongorestore --uri="mongodb://tokyo:***@localhost:27017/tokyo-app?authSource=admin" \
  --drop ./backups/2026-12-10

# Atlas: usa los snapshots automáticos del cluster (no dependen de mongodump)
```
> [!warning]
> `--drop` en restore reemplaza las colecciones. Úsalo sabiendo qué DB/backup tocas.

## Checklist de salida a producción
- [ ] `.env` real solo en el servidor (GitHub Secrets / env del host), `.env.example` en git
- [ ] `JWT_SECRET` ≥32 caracteres, distinto por entorno
- [ ] Mongo con usuario fuerte y **nunca** expuesto sin auth; en Atlas, whitelist de IPs
- [ ] CORS con orígenes exactos de producción (no `*` si usas cookies con credentials)
- [ ] HTTPS activo (Caddy lo hace solo) + cookies `secure` en producción
- [ ] `bunx prisma db push` aplicado en destino **antes** del primer arranque
- [ ] Backup probado: restaurar un `mongodump` en una DB vacía al menos una vez
- [ ] Logs: la API no debe imprimir secrets ni passwords jamás (revisa `console.log`)

Siguiente → [13 - Servicios Gratis sin Tarjeta](<13 - Servicios Gratis sin Tarjeta.md>) · Seguridad → [11 - Seguridad y Produccion](<11 - Seguridad y Produccion.md>)
