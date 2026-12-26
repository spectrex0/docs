---
tags: [tokyo-blue/devstack, arquitectura, patrones]
created: 2026-12-10
---
# 15 — Arquitectura y Patrones Avanzados

> [!abstract] De rutas sueltas a sistema mantenible
> Elysia por features + servicios finos + Prisma como repositorio.
> Sin capas teatrales: solo las que separan *transporte* de *reglas de negocio*.

## Capas que sí aportan (y las que no)
```
Ruta Elysia (transporte: parsea, valida, responde)
  └─ Servicio (reglas: permisos de negocio, orquesta Prisma)
       └─ Prisma (persistencia)
```
- **Ruta fina:** valida Zod, llama 1 servicio, mapea a HTTP. Nada de SQL en la ruta.
- **Servicio:** recibe `db` (inyectado), tira errores de dominio tipados.
- **Repo:** Prisma ya *es* tu repo — no crees otra capa `UserRepository` que solo reenvíe llamadas. Extrae repo solo si cambias de motor o necesitas mocks complejos en tests.

## Inyección sin framework (Elysia `decorate`)
```ts
// src/lib/db.ts (el singleton de la nota 04)
export const db = globalThis.prisma ?? new PrismaClient()
globalThis.prisma = db

// src/index.ts
export const app = new Elysia()
  .decorate("db", db)                 // ctx.db tipado en TODAS las rutas
  .use(usersRoutes)                    // los handlers reciben { db }
export type App = typeof app
```
```ts
// modules/users/service.ts
export class DomainError extends Error {
  constructor(public code: string, message: string, public status = 400) { super(message) }
}
export async function createUser(db: PrismaClient, input: CreateUserInput) {
  const exists = await db.user.findUnique({ where: { email: input.email } })
  if (exists) throw new DomainError("EMAIL_TAKEN", "email ya registrado", 409)
  const passwordHash = await Bun.password.hash(input.password)
  return db.user.create({ data: { ...input, passwordHash } })
}
// modules/users/index.ts
.post("/", async ({ db, body }) => stripPassword(await createUser(db, body)),
      { body: CreateUserSchema })
.onError(({ error }) => error instanceof DomainError
  ? { status: error.status, code: error.code, message: error.message }
  : { status: 500, message: "error interno" })
```

## Paginación como corresponde (cursor, no offset eterno)
Offset (`skip/take`) se degrada en listas grandes. Cursor por `(createdAt, id)`:
```ts
const page = await db.post.findMany({
  take: limit + 1,                                   // +1 para saber si hay más
  orderBy: [{ createdAt: "desc" }, { id: "desc" }],
  ...(cursor ? { cursor: { id: cursor }, skip: 1 } : {}),
  where: { published: true },
})
const hasMore = page.length > limit
const items = hasMore ? page.slice(0, limit) : page
return { items, nextCursor: hasMore ? items[items.length - 1].id : null }
```
El front guarda `nextCursor` y pide la siguiente página con `?cursor=…` (TanStack `useInfiniteQuery` cuadra perfecto).

## Soft delete y auditoría sin magia
```prisma
model Post {
  id        String    @id @default(auto()) @map("_id") @db.ObjectId
  deletedAt DateTime?
  deletedBy String?   @db.ObjectId
  // ...
}
```
- Borrar = `update({ data: { deletedAt: new Date(), deletedBy: userId } })`.
- **Todas** las lecturas filtran `deletedAt: null` (crea un helper `alive()` o filtra a mano; no confíes en que "nunca se borra").
- Para auditoría: campos `createdBy/updatedBy` seteados desde el servicio, nunca del body.

## Multi-tenancy básico con Mongo
```prisma
model Invoice {
  id       String @id @default(auto()) @map("_id") @db.ObjectId
  tenantId String @db.ObjectId
  number   String
  @@unique([tenantId, number])          // unicidad POR tenant
  @@index([tenantId, createdAt(sort: Desc)])
}
```
- El `tenantId` sale **de la sesión** (JWT/cookie), jamás del body/query.
- Toda query lleva `where: { tenantId }`. Una sola olvidada = fuga entre clientes (en E-NODE esto es sagrado).

## Versionado de API sin dolor
- Prefijo `/v1` en el cliente Elysia principal: `new Elysia({ prefix: "/v1" })`.
- Eden genera el tipo desde *tu* app: si montas v1 y v2 como dos instancias
  fusionadas, exporta `type App = typeof v1App` para el front actual y deja v2 para cuando rompas contrato.
- Romper contrato = ruta nueva, no mutar la vieja.

## Cuándo complicar (y cuándo no)
| Señal | Respuesta |
|---|---|
| 1 servicio, 1 mail, sin colas | script con setInterval alcanza ([14 - Mongo Avanzado Jobs y Observabilidad](<14 - Mongo Avanzado Jobs y Observabilidad.md>)) |
| Reglas que se repiten en 3 rutas | extrae servicio (arriba) |
| Reportes/agregaciones pesadas | pipeline Mongo directo (nota 14), no Prisma |
| Varios devs tocando el mismo módulo | features por carpeta ya lo ordena; no necesitas hexagonal completo |

Siguiente → [16 - Auth Avanzada y Autorizacion](<16 - Auth Avanzada y Autorizacion.md>)
