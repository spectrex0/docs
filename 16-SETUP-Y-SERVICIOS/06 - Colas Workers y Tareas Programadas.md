---
tags: [setup, backend, colas, workers, redis]
created: 2026-12-14
---
# Colas, workers y tareas programadas

> [!abstract] Lo que no debe bloquear la request: emails, imagenes, backups, scraping...

## Por qué

```text
Request HTTP → responde rápido (encola)     → 200 en 50 ms
Cola          → worker la procesa          → reintentos, paralelismo, persistencia
```

Si un email tarda 3s o falla, el usuario no debería esperar ni perder la acción.

## 1. Cola en la misma BD (la más simple)

Si tu app es pequeña (Bun + Mongo/Postgres), una colección `jobs` basta:

```text
jobs: { _id, type, payload, status: pending|running|done|failed, attempts, runAt, lockedAt, lastError }
```

Worker en proceso:

```ts
setInterval(async () => {
  const job = await db.jobs.findOneAndUpdate(
    { status: 'pending', runAt: { $lte: new Date() } },
    { $set: { status: 'running', lockedAt: new Date() } },
    { sort: { runAt: 1 } }
  )
  if (!job) return
  try {
    await handlers[job.type](job.payload)
    await db.jobs.updateOne({ _id: job._id }, { $set: { status: 'done' } })
  } catch (e) {
    const attempts = job.attempts + 1
    await db.jobs.updateOne({ _id: job._id }, {
      $set: { status: attempts >= 5 ? 'failed' : 'pending', lastError: String(e), attempts },
      $inc: {},
    })
  }
}, 1000)
```

Claves: `findOneAndUpdate` atómico (evita que dos workers tomen el mismo job), `attempts` con backoff, `lockedAt` para recuperar jobs colgados.

## 2. Redis + BullMQ (el estándar en Node/Bun)

```sh
docker run -d --name redis -p 6379:6379 redis:7
```

```ts
import { Queue, Worker } from 'bullmq'

const connection = { host: 'localhost', port: 6379 }
const emailQueue = new Queue('email', { connection })

// productor (en la API)
await emailQueue.add('welcome', { userId }, {
  attempts: 5,
  backoff: { type: 'exponential', delay: 2000 },
  removeOnComplete: 1000,
})

// consumidor (en otro proceso)
new Worker('email', async (job) => {
  await sendWelcomeEmail(job.data.userId)
}, { connection, concurrency: 5 })
```

```sh
docker compose up -d redis api worker
docker compose logs -f worker
```

BullMQ te da reintentos, backoff, prioridad, delay, cron (repeatables), eventos y dashboard (**Bull Board**).

## 3. Cron / tareas programadas

En el servidor:

```text
# crontab -e
0 3 * * * /home/tokyo/scripts/backup.sh >> /var/log/backup.log 2>&1
*/5 * * * * /home/tokyo/scripts/health.sh
```

En la app (Bun):

```ts
import { Cron } from 'croner'

new Cron('0 3 * * *', () => runBackup())
```

O con BullMQ repeatable jobs si ya tienes Redis.

## 4. Patrones que evitan dolores

- **Idempotencia**: el mismo job dos veces no debe duplicar efectos (`if (alreadyDone) return`).
- **Backoff exponencial + jitter** para no martillar un servicio caído.
- **Dead letter queue**: tras N intentos, guarda el job fallido y alerta.
- **Payload pequeño**: guarda IDs, no archivos gigantes.
- **Timeout por job**: mata tareas colgadas.
- **Observabilidad**: métrica de jobs pendientes/fallidos; alerta si crece la cola.

## 5. Cuándo NO usar cola

- Operación < 100 ms sin efectos externos
- Si un job fallido es aceptable y reintentable por el usuario
- Si no tienes un worker separado y el volumen es bajo: un `setInterval` con la BD cubre.

## 6. Docker compose con worker

```yaml
services:
  redis: { image: redis:7, restart: unless-stopped }
  api: { build: ./api, depends_on: [redis] }
  worker:
    build: ./api
    command: ["bun", "src/worker.ts"]
    depends_on: [redis]
```

Mismo código, proceso distinto: escala con `docker compose up -d --scale worker=3`.
