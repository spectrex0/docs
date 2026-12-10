---
tags: [tokyo-blue/devstack, sistemas, resiliencia]
created: 2026-12-10
---
# 21 — Sistemas distribuidos y resiliencia (aplicado)

> [!abstract] Pensar en fallos antes de que pasen
> Idempotencia, reintentos con backoff, circuit breaker, caché bien puesta
> y escalado sin humo: los patrones que separan “funciona en mi laptop” de
> “funciona el martes a las 3am con usuarios”.

## Idempotencia: el mismo pago/click no debe cobrar dos veces
Patrón: el cliente manda `Idempotency-Key` única por operación; el servidor
guarda la primera respuesta y la devuelve en reintentos.
```prisma
model IdempotencyKey {
  id        String   @id @default(auto()) @map("_id") @db.ObjectId
  key       String   @unique
  userId    String   @db.ObjectId
  status    Int      // status HTTP guardado
  response  String   // JSON serializado
  createdAt DateTime @default(now())
  @@index([userId, key])
}
```
```ts
.post("/payments", async ({ body, headers, userId }) => {
  const key = headers["idempotency-key"]
  if (key) {
    const prev = await db.idempotencyKey.findUnique({ where: { key } })
    if (prev) return { status: prev.status, body: JSON.parse(prev.response) }
  }
  const result = await chargeCard(body)              // tu lógica real
  if (key) await db.idempotencyKey.create({
    data: { key, userId, status: 201, response: JSON.stringify(result) },
  })
  return { status: 201, body: result }
})
```
> [!warning] Carrera clásica
> Dos reintentos simultáneos pueden pasar el chequeo a la vez. El índice `@unique`
> en `key` es tu seguro: el segundo `create` explota con P2002 — atrapa ese error y devuelve la respuesta guardada.

## Reintentos con backoff exponencial + jitter
```ts
export async function withRetry<T>(fn: () => Promise<T>, tries = 4, baseMs = 200): Promise<T> {
  let lastErr: unknown
  for (let i = 0; i < tries; i++) {
    try { return await fn() } catch (e) {
      lastErr = e
      const wait = baseMs * 2 ** i + Math.random() * 100   // jitter: desincroniza reintentos
      await Bun.sleep(wait)
    }
  }
  throw lastErr
}
// úsalo solo en operaciones SEGURAS de reintentar (GETs, idempotentes).
// Para POST no idempotentes: primero la clave de idempotencia de arriba.
```

## Circuit breaker mínimo (corta la hemorragia cuando un servicio muere)
```ts
export class CircuitBreaker {
  private failures = 0
  private openUntil = 0
  constructor(private threshold = 5, private cooldownMs = 30_000) {}
  async exec<T>(fn: () => Promise<T>): Promise<T> {
    if (Date.now() < this.openUntil) throw new Error("circuit open")
    try {
      const r = await fn()
      this.failures = 0
      return r
    } catch (e) {
      if (++this.failures >= this.threshold) this.openUntil = Date.now() + this.cooldownMs
      throw e
    }
  }
}
const breaker = new CircuitBreaker()
await breaker.exec(() => chargeCard(body))   // si el gateway está caído, fallas rápido en vez de amontonar timeouts
```

## Caché bien puesta (estrategias sin superstición)
| Estrategia | Cuándo | Riesgo |
|---|---|---|
| Cache-aside (lee→miss→carga→guarda) | Lecturas calientes (catálogo, perfil) | Dato stale hasta el TTL/invalidación |
| Write-through | Escrituras preceden lecturas frecuentes | Latencia de escritura sube |
| Stale-while-revalidate | Contenido tolerante a segundos/minutos viejos | Complejidad de revalidación |
| CDN/edge (Pages/Workers) | Estáticos y APIs públicas | Invalidación por URL; datos privados nunca en caché pública |

Regla: cachea *después* de medir ([17 - Rendimiento y Escalado](<17 - Rendimiento y Escalado.md>)), con TTL corto e invalidación en el write.

## Escalar sin reescribir: primero stateless
- Tu API ya es stateless si la sesión va en JWT/cookie y los jobs en cola ([14 - Mongo Avanzado Jobs y Observabilidad](<14 - Mongo Avanzado Jobs y Observabilidad.md>)): entonces puedes correr **dos réplicas** detrás de Caddy/Render y repartir.
- Estado compartido fuera del proceso: Mongo (datos), Redis/Upstash (rate-limit, caché, colas). En memoria solo vive lo desechable.
- **Sharding/replica sets de Mongo** son para cuando el disco/CPU de un nodo no dan: Atlas lo resuelve desde el panel; no es un paso previo.
- El cuello casi siempre será la DB: índices ([17 - Rendimiento y Escalado](<17 - Rendimiento y Escalado.md>)) antes que más réplicas de API.

Siguiente → [22 - Elysia y Bun Avanzado](<22 - Elysia y Bun Avanzado.md>)
