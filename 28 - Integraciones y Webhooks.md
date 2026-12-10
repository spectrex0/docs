---
tags: [tokyo-blue/devstack, integraciones, webhooks]
created: 2026-12-10
---
# 28 — Integraciones y Webhooks (salientes y entrantes)

> [!abstract] Conectarte con el mundo sin romperte
> Webhooks salientes firmados con HMAC, receptores idempotentes que responden
> rápido y procesan en cola, y API keys de terceros guardadas como hashes.

## Webhooks salientes firmados (tu API avisa a clientes)
```ts
import { createHmac } from "node:crypto"   // Bun soporta node:crypto

export async function emitWebhook(url: string, secret: string, event: unknown) {
  const ts = Date.now().toString()
  const body = JSON.stringify(event)
  const signature = createHmac("sha256", secret).update(`${ts}.${body}`).digest("hex")
  const res = await fetch(url, {
    method: "POST",
    headers: {
      "content-type": "application/json",
      "x-webhook-timestamp": ts,
      "x-webhook-signature": signature,
    },
    body,
  })
  if (!res.ok) throw new Error(`webhook ${url} -> ${res.status}`)
}
```
- Reintentos: encola el envío con backoff ([14 - Mongo Avanzado Jobs y Observabilidad](<14 - Mongo Avanzado Jobs y Observabilidad.md>)), nunca en medio del request del usuario.
- Firma sobre `${ts}.${body}`: el receptor puede rechazar firmas viejas (tolerancia ~5 min) contra replay.

## Receptor de webhooks entrantes (responde 200 ya, procesa después)
```ts
import { createHmac, timingSafeEqual } from "node:crypto"

model WebhookEvent {                      // schema.prisma (dedupe)
  id             String   @id @default(auto()) @map("_id") @db.ObjectId
  provider       String
  providerEventId String  @unique
  payload        Json
  processedAt    DateTime?
  receivedAt     DateTime @default(now())
}
```
```ts
.post("/webhooks/provider", async ({ request, set }) => {
  const raw = await request.text()                    // ¡firmas sobre el body CRUDO, no parseado!
  const ts = request.headers.get("x-webhook-timestamp") ?? ""
  const sig = request.headers.get("x-webhook-signature") ?? ""
  const expected = createHmac("sha256", process.env.WEBHOOK_SECRET!)
    .update(`${ts}.${raw}`).digest("hex")
  const ok = sig.length === expected.length &&
    timingSafeEqual(Buffer.from(sig), Buffer.from(expected))
  if (!ok || Date.now() - Number(ts) > 5 * 60_000) { set.status = 401; return { ok: false } }

  const event = JSON.parse(raw)
  await db.webhookEvent.upsert({                      // idempotente por dedupe único
    where: { providerEventId: String(event.id) },
    update: {},
    create: { provider: "provider", providerEventId: String(event.id), payload: event },
  })
  return { ok: true }                                 // 200 rápido; el trabajo va a la cola
})
```
> [!warning] Proveedores reales (Stripe, Resend…)
> Cada uno trae *su* esquema de firma: usa su librería/verificador oficial
> (p. ej. el SDK de Resend para sus webhooks con Svix) sobre el body crudo.
> No reinventes la firma de un tercero: verifícala con su método documentado.

## API keys para terceros (hash en reposo, prefijo visible)
```ts
// crear key: se muestra UNA vez completa; en DB solo viaja el hash
const secret = "tb_" + crypto.randomUUID().replaceAll("-", "")
const hash = new Bun.CryptoHasher("sha256").update(secret).digest("hex")
await db.apiKey.create({ data: { prefix: secret.slice(0, 12), keyHash: hash, userId, scopes: ["read:invoices"] }})
return { key: secret }                                // ← único momento en que existe en texto claro

// verificar por request: hashea lo que llega y busca por hash (índice único)
const presented = request.headers.get("x-api-key") ?? ""
const presentedHash = new Bun.CryptoHasher("sha256").update(presented).digest("hex")
const record = await db.apiKey.findUnique({ where: { keyHash: presentedHash } })
if (!record || record.revokedAt) return { status: 401, message: "api key invalida" }
// scopes: chequea que record.scopes incluya lo que la ruta necesita (p. ej. "invoices:write")
```
- `prefix` visible ayuda a rotar/revocar (“la key que termina en …9f3” sin revelar el secreto).
- Rotar = crear nueva + revocar la vieja (`revokedAt`), sin downtime.

## Checklist de integraciones sanas
- [ ] Todo webhook saliente firmado + reintentable por cola; entrante verificado sobre body crudo
- [ ] Dedupe por id de evento único (upsert) antes de procesar dos veces lo mismo
- [ ] Secretos de terceros solo en `.env` del servidor ([10 - Despliegue y DevOps](<10 - Despliegue y DevOps.md>)), nunca en el front
- [ ] API keys de clientes hasheadas en DB, revocables, con scopes mínimos
- [ ] Timeouts cortos en fetches salientes (un tercero lento no debe amarrar tu request)

Volver al índice → [00 - MOC Backend Frontend](<00 - MOC Backend Frontend.md>)
