---
tags: [tokyo-blue/devstack, rendimiento, escalado]
created: 2026-12-10
---
# 17 — Rendimiento y Escalado

> [!abstract] Primero mide, después optimiza
> En este stack casi todo va rápido por defecto (Bun+Elysia). Los cuellos
> reales aparecen en: queries sin índice, payloads gigantes y N+1 de manual.

## Las 5 palancas que más rinden (en orden)
1. **Índices en los filtros frecuentes.** Sin índice, cada `findFirst` escanea la colección.
   Regla ESR: *Equality → Sort → Range*. En Prisma: `@@index([tenantId, createdAt(sort: Desc)])`.
2. **`select` en Prisma** — trae solo lo que la pantalla usa:
   ```ts
   await db.user.findMany({ select: { id: true, name: true, email: true }, take: 50 })
   ```
3. **Paginación por cursor** una vez que hay miles de filas ([15 - Arquitectura y Patrones Avanzados](<15 - Arquitectura y Patrones Avanzados.md>)).
4. **Sin N+1:** resuelve relaciones con `include` en una sola query, o agrupa IDs y has *una* segunda query con `in`. Nunca `await` dentro de un `map` sobre filas: batch primero, ordena después.
5. **Caché donde duele** (siguiente sección) — solo tras medir qué endpoint es lento.

## Cache-aside con Redis/Upstash (patrón mínimo)
```ts
import Redis from "ioredis"
const redis = new Redis(process.env.REDIS_URL!)   // Upstash free sirve (ver nota 13)

async function getPostCached(id: string) {
  const key = `post:${id}`
  const hit = await redis.get(key)
  if (hit) return JSON.parse(hit)
  const post = await db.post.findUnique({ where: { id } })
  if (post) await redis.set(key, JSON.stringify(post), "EX", 60)  // TTL 60s
  return post
}
// al MUTAR ese post: await redis.del(`post:${id}`)  // invalida en el write
```
- Cachea lecturas calientes y caras (detalles, conteos, catálogos).
- TTL corto + invalidación en escritura > caché eterna "por si acaso".
- Sin Redis (modo $0 en una sola máquina): `Map` en memoria con TTL — válido hasta que escales a >1 instancia.

## Pool de conexiones (Prisma + Mongo)
- Prisma maneja su pool; en serverless/edge usa **accelerate/direct connection** según el caso.
- En Bun de proceso único, una instancia singleton ([04 - MongoDB y Prisma](<04 - MongoDB y Prisma.md>)) evita pools duplicados por hot-reload.
- Síntoma de pool corto: errores de timeout bajo carga paralela → sube `connection_limit` en la URI de Prisma para SQL*
  y revisa `maxPoolSize` del driver en Mongo.

\*Nota: `connection_limit` es parámetro de Postgres en Prisma; en Mongo el pool lo gobierna el driver (`maxPoolSize` en la URI `mongodb://…?maxPoolSize=20`).

## Front rápido (lo que se nota)
- Rutas con lazy load (`React.lazy` / lazy en tu router) para no descargar todo al inicio.
- Imágenes: `loading="lazy"` + formatos WebP/AVIF; nada de PNGs de 3 MB de fondo.
- Fuentes: `font-display: swap` y preconnect a dominios críticos.
- Mide con Lighthouse (`bunx lighthouse http://localhost:5173 --view`) y ataca el LCP primero.

## Pruebas de carga honestas y chicas
```bash
bun add -d autocannon     # o k6 si quieres scripts con checks
bunx autocannon -c 20 -d 30 http://localhost:3000/ping
bunx autocannon -c 20 -d 30 -m POST -H "content-type: application/json" \
  -b '{"email":"a@b.com","password":"password123"}' http://localhost:3000/auth/login
```
Mide `/ping` (techo del servidor) vs un endpoint con DB: la diferencia es tu costo real por request.

## Escalar cuando crezca (mapa mental, noNow)
| Señal | Siguiente paso |
|---|---|
| 1 instancia no da abasto | API **stateless** (sin memoria de sesión local) + 2 réplicas tras el balanceador (Caddy/Vercel/Render) |
| Mongo es el cuello | índices primero; luego caché; recién después sharding/replica set (Atlas lo trae) |
| Jobs pesados en la API | muévelos a la cola de [14 - Mongo Avanzado Jobs y Observabilidad](<14 - Mongo Avanzado Jobs y Observabilidad.md>) |
| Latencia geográfica | front en Pages (edge) + API cerca de la DB; caché en el borde si el dato lo tolera |

> [!tip] La regla que ahorra semanas
> Índices + `select` + paginación resuelven el 90%. Redis y réplicas son para el otro 10% — llega ahí cuando las métricas lo pidan, no antes.

Siguiente → [18 - Testing Avanzado y CICD](<18 - Testing Avanzado y CICD.md>)
