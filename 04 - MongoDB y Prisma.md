---
tags: [tokyo-blue/devstack, mongodb, prisma]
created: 2026-12-10
---
# 04 — MongoDB + Prisma (con Bun)

> [!warning] Mongo ≠ SQL disfrazado
> Prisma funciona con Mongo, pero el modelo mental cambia: documentos flexibles,
> **sin migraciones SQL** (`db push` manda), relaciones como IDs escalares/listas
> y transacciones limitadas. Esta nota te ahorra los tropiezos típicos.

## Levanta Mongo en local (Docker)
```yaml
# docker-compose.yml (raíz del proyecto)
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
docker compose up -d mongo
# DATABASE_URL para desarrollo local:
# mongodb://tokyo:tokyo123@localhost:27017/tokyo-app?authSource=admin
```

## Schema de Prisma para Mongo (el patrón correcto)
```prisma
// prisma/schema.prisma
generator client { provider = "prisma-client-js" }   // o "prisma-client" en Prisma 6/7 según versión instalada
datasource db {
  provider = "mongodb"
  url      = env("DATABASE_URL")
}

model User {
  id           String   @id @default(auto()) @map("_id") @db.ObjectId
  email        String   @unique
  name         String
  passwordHash String
  posts        Post[]   // relación: en Mongo es lista de ObjectId referenciados
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
  @@index([email])
}

model Post {
  id        String   @id @default(auto()) @map("_id") @db.ObjectId
  title     String
  body      String
  author    User     @relation(fields: [authorId], references: [id], onDelete: Cascade)
  authorId  String   @db.ObjectId
  tags      String[]
  createdAt DateTime @default(now())
}
```

> [!important] Las 4 reglas de Prisma+Mongo
> 1. Todo modelo necesita `id String @id @default(auto()) @map("_id") @db.ObjectId`.
> 2. Sin migraciones: se usa **`bunx prisma db push`** contra la base.
> 3. Las relaciones son **referencias por ObjectId** (no hay FKs ni joins
>    relacionales de verdad): `include` funciona, pero tú administras consistencia.
> 4. Nada de `@unique` olvidados: en Mongo, sin índice único Prisma **no** valida duplicados por ti en runtime más allá del índice.

## Flujo diario con Prisma
```bash
bun add -d prisma
bun add @prisma/client
bunx prisma init --datasource-provider mongodb   # crea schema + .env
bunx prisma db push                              # crea/actualiza colecciones e índices
bunx prisma studio                               # UI visual de datos (puerto 5555)
bunx prisma generate                             # regenera el cliente tras cambiar el schema
```

## Cliente (singleton para que el hot-reload no duplique conexiones)
```ts
// src/lib/db.ts
import { PrismaClient } from "@prisma/client"

const g = globalThis as unknown as { prisma?: PrismaClient }
export const db = g.prisma ?? new PrismaClient()
if (process.env.NODE_ENV !== "production") g.prisma = db
```
En Elysia lo inyectas con `.decorate({ db })` o importas `db` donde lo necesites.

## Consultas que usarás todo el tiempo
```ts
await db.user.findUnique({ where: { email } })
await db.user.findMany({ take: 20, skip: 20, orderBy: { createdAt: "desc" } })   // paginación offset
await db.user.create({ data: { email, name, passwordHash } })
await db.user.update({ where: { id }, data: { name } })
await db.post.findMany({ where: { authorId }, include: { author: true } })
await db.user.upsert({ where: { email }, update: {}, create: { email, name, passwordHash } }) // seed idempotente
await db.$disconnect()
```

## Seed con Bun (script reutilizable)
```ts
// prisma/seed.ts
import { db } from "../src/lib/db"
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
bun run prisma/seed.ts
# tip: package.json -> "scripts": { "seed": "bun run prisma/seed.ts" }
```

## Mongo a mano cuando Prisma se queda corto
- **Agregaciones** (`$match`, `$group`, `$lookup`): usa el driver nativo
  (`db.$runCommandRaw(...)` con Prisma, o `mongodb` directo) para reportes.
- **Índices compuestos**: `@@index([authorId, createdAt(sort: Desc)])` en el schema,
  o `createIndex` directo en mongosh — luego `db push` para alinearlos.
- **mongosh** para inspeccionar en vivo:
```bash
mongosh "mongodb://tokyo:tokyo123@localhost:27017/tokyo-app?authSource=admin"
db.getCollectionNames()
db.user.find().limit(5)
db.user.getIndexes()
db.runCommand({ ping: 1 })
```

## Prisma vs Mongoose vs driver nativo (cuándo cuál)
| Criterio | Prisma | Mongoose | Driver `mongodb` |
|---|---|---|---|
| Tipos end-to-end | ⭐ schema → cliente tipado | buenos (schema + infer) | manuales |
| Modelos flexibles/guards por documento | rígido a propósito | ⭐⭐⭐ hooks/middleware por modelo | lo que escribas |
| Agregaciones complejas | limitado (raw) | bueno | ⭐⭐⭐ total |
| Curva para equipos SQL | bajísima | media | media |
| Con Elysia + TS estricto | **defecto en esta guía** | si vives de hooks Mongoose | reportes/scripts sueltos |

> [!tip] Truco de relaciones en Mongo
> ¿La relación es **del dueño** (un user y *sus* posts que nacen/mueren con él)?
> **Embebe** documentos (array dentro del user): lecturas en 1 query, sin joins.
> ¿Es **referencia compartida** (muchos usuarios comentan posts de otros)?
> Referencia por ObjectId + `include`. Decidir esto bien vale más que cualquier librería.

## Errores frecuentes (puente a la nota de debug)
- `P1001` no conecta: Mongo apagado, puerto o `authSource` equivocado.
- “Invalid ObjectId”: pasaste un string que no es hex de 24 chars donde va un `@db.ObjectId`.
- Prisma “no encuentra” un modelo tras editar schema: falta `bunx prisma generate`.
- Duplicados de email sin error: faltó `@unique` + `db push`.

Siguiente: [05 - Frontend React Vite TS](<05 - Frontend React Vite TS.md>) · Integración completa: [06 - Full-Stack Elysia Eden Prisma](<06 - Full-Stack Elysia Eden Prisma.md>)
