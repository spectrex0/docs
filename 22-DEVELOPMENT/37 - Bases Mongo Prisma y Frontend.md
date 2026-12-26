---
tags: [tokyo-blue/devstack, bases, mongodb, prisma, frontend]
created: 2026-12-10
---
# 37 — Bases desde cero: Mongo (Docker) + Prisma + Frontend

> [!abstract] La otra mitad de la base
> Mongo local con Docker, primer schema de Prisma andando y el front Vite
> conectado. El detalle conceptual está en [04 - MongoDB y Prisma](<04 - MongoDB y Prisma.md>) y
> [05 - Frontend React Vite TS](<05 - Frontend React Vite TS.md>); aquí va la **secuencia exacta**.

## Paso 1 — Docker mínimo (motor para Mongo local)
```bash
docker --version
docker compose version        # debe responder el plugin v2 ("Docker Compose version v2…")
docker run --rm hello-world   # si este truena por permisos, falta el grupo docker:
sudo usermod -aG docker "$USER"   # luego CIERRA SESION y entra de nuevo
```
> [!warning] `permission denied` al usar docker
> Casi siempre es el grupo: `usermod -aG docker` surte efecto al **reloguear**.
> Como atajo sin reloguear: `newgrp docker` en la terminal actual.

## Paso 2 — Mongo local con Docker Compose
```yaml
# docker-compose.yml (en la raíz de tu proyecto)
services:
  mongo:
    image: mongo:7
    container_name: tokyo-mongo
    restart: unless-stopped
    ports: ["27017:27017"]
    environment:
      MONGO_INITDB_ROOT_USERNAME: tokyo
      MONGO_INITDB_ROOT_PASSWORD: tokyo123
    volumes: ["mongo-data:/data/db"]
volumes: { mongo-data: {} }
```
```bash
docker compose up -d
docker ps                                   # tokyo-mongo debe salir "Up"
docker exec -it tokyo-mongo mongosh -u tokyo -p tokyo123 --authenticationDatabase admin \
  --eval 'db.runCommand({ ping: 1 })'       # → { ok: 1 }
```

## Paso 3 — Prisma base (archivos a mano, sin asistente interactivo)
Dentro de `apps/api` (o tu carpeta de API):
```bash
bun add -d prisma
bun add @prisma/client
```
```bash
# .env (en apps/api) — esta URI es SOLO para Mongo local con root user
DATABASE_URL="mongodb://tokyo:tokyo123@localhost:27017/tokyo-app?authSource=admin"
JWT_SECRET=cambia-esto-por-algo-de-32-o-mas-caracteres
```
```prisma
// prisma/schema.prisma (mínimo viable; el completo está en [[04 - MongoDB y Prisma]])
generator client { provider = "prisma-client-js" }
datasource db {
  provider = "mongodb"
  url      = env("DATABASE_URL")
}

model User {
  id           String   @id @default(auto()) @map("_id") @db.ObjectId
  email        String   @unique
  name         String
  passwordHash String
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
}
```
```bash
bunx prisma db push        # crea colección + índices y genera el cliente
bunx prisma studio         # opcional: mira la colección vacía en :5555 (Ctrl+C para salir)
```
Seed mínimo (crea el primer usuario, idempotente con `upsert`):
```ts
// prisma/seed.ts
import { PrismaClient } from "@prisma/client"
const db = new PrismaClient()
const passwordHash = await Bun.password.hash("password123")
await db.user.upsert({
  where: { email: "admin@tokyo.local" },
  update: {},
  create: { email: "admin@tokyo.local", name: "Admin", passwordHash },
})
console.log("seed ok")
await db.$disconnect()
```
```bash
bun pkg set scripts.seed="bun run prisma/seed.ts"
bun run seed               # → seed ok
docker exec -it tokyo-mongo mongosh -u tokyo -p tokyo123 --authenticationDatabase admin \
  tokyo-app --eval 'db.user.countDocuments()'    # → 1
```

## Paso 4 — Frontend base (Vite + React + TS + Tailwind v4)
```bash
bun create vite@latest web -- --template react-ts
cd web
bun install
bun add -d tailwindcss @tailwindcss/vite
```
```ts
// vite.config.ts (completo: react + tailwind + proxy dev a la API)
import { defineConfig } from "vite"
import react from "@vitejs/plugin-react"
import tailwindcss from "@tailwindcss/vite"

export default defineConfig({
  plugins: [react(), tailwindcss()],
  server: {
    port: 5173,
    proxy: { "/api": "http://localhost:3000" },
  },
})
```
```css
/* src/index.css (reemplaza el contenido) */
@import "tailwindcss";
```
```bash
bun run dev                # http://localhost:5173 → plantilla de Vite andando
bunx tsc --noEmit          # tipos OK (Vite no chequea tipos al compilar)
```

## Paso 5 — Ensamblaje monorepo (todo junto)
```bash
mkdir -p ~/tokyo-app/apps ~/tokyo-app/packages
# mueve/trabaja tus carpetas como apps/api, apps/web y crea packages/shared
cd ~/tokyo-app
bun init -y
bun pkg set workspaces '["apps/*","packages/*"]'
bun install                # enlaza workspaces y hoistea lo común
```
- API: `bun run --cwd apps/api dev` · Front: `bun run --cwd apps/web dev`
  (o dos paneles tmux — tu layout de [14 - Mongo Avanzado Jobs y Observabilidad](<14 - Mongo Avanzado Jobs y Observabilidad.md>)).
- El contrato completo a partir de aquí: [06 - Full-Stack Elysia Eden Prisma](<06 - Full-Stack Elysia Eden Prisma.md>).

## Checklist de la base completa
- [ ] `docker compose ps` → mongo `Up`; ping = `{ ok: 1 }`
- [ ] `bunx prisma db push` sin errores y `studio` muestra la colección `User`
- [ ] `bun run seed` → contador de usuarios = 1
- [ ] Vite en `:5173` carga y `tsc --noEmit` limpio en front y api

Siguiente → [38 - Verificacion de Base Sana](<38 - Verificacion de Base Sana.md>)
