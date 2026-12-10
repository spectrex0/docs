---
tags: [tokyo-blue/devstack, fullstack, monorepo]
created: 2026-12-10
---
# 06 — Full-Stack: Elysia + Eden + Prisma + Mongo (monorepo)

> [!abstract] La receta completa
> Monorepo con Bun workspaces: `apps/api` (Elysia), `apps/web` (React+Vite)
> y `packages/shared` (schemas Zod). El front consume el back con **Eden
> Treaty tipado** y los datos viven en **MongoDB vía Prisma** ([04 - MongoDB y Prisma](<04 - MongoDB y Prisma.md>)).

## Estructura del monorepo
```
tokyo-app/
├── package.json                  # workspaces + scripts raíz
├── docker-compose.yml            # mongo (+ api/web opcionales)
├── .env                          # DATABASE_URL, JWT_SECRET (nunca commitear)
├── apps/
│   ├── api/
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   ├── prisma/
│   │   │   ├── schema.prisma     # ← el de [[04 - MongoDB y Prisma]]
│   │   │   └── seed.ts
│   │   └── src/
│   │       ├── index.ts          # app + export type App
│   │       ├── lib/db.ts         # Prisma singleton
│   │       └── modules/          # users/, posts/, auth/ (un Elysia por feature)
│   └── web/                      # Vite + React ([[05 - Frontend React Vite TS]])
└── packages/
    └── shared/
        ├── package.json          # { "name": "@tokyo/shared", "main": "src/index.ts", "types": "src/index.ts" }
        └── src/
            ├── schemas.ts        # Zod: CreateUserSchema, LoginSchema...
            └── index.ts          # re-exporta schemas y tipos
```

## package.json raíz (workspaces estilo Bun)
```jsonc
{
  "name": "tokyo-app",
  "private": true,
  "workspaces": ["apps/*", "packages/*"],
  "scripts": {
    "dev:api": "bun run --cwd apps/api dev",
    "dev:web": "bun run --cwd apps/web dev",
    "db:push": "bunx prisma db push --schema apps/api/prisma/schema.prisma",
    "seed": "bun run --cwd apps/api seed"
  }
}
```
> [!tip] En dos terminales tmux
> Si tu Bun no traga `--filter`, abre dos paneles: `bun run --cwd apps/api dev` (Elysia --hot)
> y `bun run --cwd apps/web dev` (Vite). Simple y predecible.

## El backend mínimo pero completo (`apps/api/src/index.ts`)
```ts
import { Elysia } from "elysia"
import cors from "@elysiajs/cors"
import { jwt } from "@elysiajs/jwt"
import { cookie } from "@elysiajs/cookie"
import { db } from "./lib/db"
import { CreateUserSchema } from "@tokyo/shared"

export const app = new Elysia()
  .use(cors({ origin: ["http://localhost:5173"], credentials: true }))
  .use(jwt({ name: "jwt", secret: process.env.JWT_SECRET!, exp: "7d" }))
  .use(cookie())
  .post("/auth/register", async ({ body }) => {
    const passwordHash = await Bun.password.hash(body.password)
    const user = await db.user.create({ data: { ...body, passwordHash } })
    const { passwordHash: _, ...pub } = user
    return pub
  }, { body: CreateUserSchema })
  .post("/auth/login", async ({ body, jwt, cookie }) => {
    const user = await db.user.findUnique({ where: { email: body.email } })
    if (!user || !(await Bun.password.verify(body.password, user.passwordHash)))
      return { status: 401, message: "credenciales invalidas" }
    const token = await jwt.sign({ sub: user.id, email: user.email })
    cookie.auth.set({ value: token, httpOnly: true, path: "/", sameSite: "lax", maxAge: 7 * 86400 })
    const { passwordHash: _, ...pub } = user
    return pub
  })
  .get("/auth/me", async ({ jwt, cookie }) => {
    const payload = await jwt.verify(cookie.auth.value)
    if (!payload) return { status: 401, message: "sin sesion" }
    return db.user.findUnique({ where: { id: String(payload.sub) } })
  })
  .listen(3000)

export type App = typeof app   // ★ Eden consume ESTE tipo — no crear otra instancia
```

## El front consume sin escribir fetch (`apps/web/src/lib/api.ts`)
```ts
import { treaty } from "@elysiajs/eden"
import type { App } from "../../api/src/index"

export const api = treaty<App>("http://localhost:3000", {
  fetcher: (url, init) => fetch(url, { ...init, credentials: "include" }),
})

// uso con TanStack Query:
const { data, error } = await api.auth.login.post({ email, password })
if (error) throw new Error(error.value.message)
// data: tipado desde el schema Prisma + lo que devuelva la ruta. Cero cliente manual.
```

## Docker Compose completo (mongo local; api/web cuando despliegues)
```yaml
services:
  mongo:
    image: mongo:7
    ports: ["27017:27017"]
    environment:
      MONGO_INITDB_ROOT_USERNAME: tokyo
      MONGO_INITDB_ROOT_PASSWORD: tokyo123
    volumes: ["mongo-data:/data/db"]
  api:
    build: ./apps/api
    ports: ["3000:3000"]
    environment:
      DATABASE_URL: mongodb://tokyo:tokyo123@mongo:27017/tokyo-app?authSource=admin
      JWT_SECRET: ${JWT_SECRET:?ponlo-en-tu-.env}
    depends_on: [mongo]
volumes: { mongo-data: {} }
```
```dockerfile
# apps/api/Dockerfile
FROM oven/bun:1 AS base
WORKDIR /app
COPY package.json bun.lock* ./
COPY apps/api/package.json apps/api/package.json
COPY packages/shared/package.json packages/shared/package.json
RUN bun install --frozen-lockfile || bun install
COPY . .
RUN bunx prisma generate --schema apps/api/prisma/schema.prisma
EXPOSE 3000
CMD ["bun", "run", "apps/api/src/index.ts"]
```
> [!warning] Prisma en Docker
> `prisma generate` corre en build; el schema debe poder encontrar
> `DATABASE_URL` solo en runtime (generate no conecta). Si el build falla por
> engine nativo, fija `PRISMA_CLI_BINARY_TARGETS=linux-musl-openssl-3.0.x`
> según la imagen (alpine vs debian) — o usa imagen debian de Bun para evitar el baile.

## Despliegue rápido sin Docker
```bash
# API como binario único (Bun embebido): ideal VPS chico
bun build --compile apps/api/src/index.ts --outfile server
./server   # lee DATABASE_URL / JWT_SECRET del entorno
```
Mongo en Atlas (nube): crea cluster → Network Access permite tu IP → connection string
`mongodb+srv://...` en `DATABASE_URL`. Sin whitelist, Prisma da `P1001`.

## Checklist de producción
- [ ] `JWT_SECRET` largo y solo en `.env`/secretos del host (nunca en git)
- [ ] CORS con orígenes explícitos (nada de `origin: true` si usas credentials)
- [ ] Cookies `httpOnly` + `sameSite` (y `secure` si hay HTTPS)
- [ ] Rate-limit en `/auth/login` (plugin `@elysiajs/rate-limit`)
- [ ] Passwords hasheados con `Bun.password.hash` (argon2), nunca texto plano
- [ ] Respuestas siempre sin `passwordHash` (destructuring `const { passwordHash, ...pub } = user`)
- [ ] `.env` en `.gitignore` y backups de Mongo (`mongodump`) programados

## Errores de integración típicos
| Síntoma | Causa | Arreglo |
|---|---|---|
| Eden pierde tipos / todo `any` | segunda instancia de `app` o tipo viejo | una sola app exportada; reinicia el server TS del editor |
| Front 401 siempre | cookie no viaja | `credentials: "include"` en treaty + CORS `credentials: true` y origen exacto |
| Prisma `P1001` en Docker | host `localhost` dentro del contenedor | usa el nombre del servicio: `mongo` |
| `ObjectId` inválido | string de 24 hex mal formado | valida con Zod `z.string().regex(/^[0-9a-fA-F]{24}$/)` en params |

Siguiente → [07 - Trucos y Comandos](<07 - Trucos y Comandos.md>) · Problemas: [08 - Errores Comunes y Debug](<08 - Errores Comunes y Debug.md>)
