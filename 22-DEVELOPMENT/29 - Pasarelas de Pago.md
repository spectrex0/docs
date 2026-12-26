---
tags: [tokyo-blue/devstack, pagos, stripe]
created: 2026-12-10
---
# 29 — Pasarelas de pago (Stripe a fondo + alternativas)

> [!abstract] Regla nº1 de pagos
> **El dinero se cobra en el servidor y se confirma por webhook.**
> Nada de confiar en el "pago exitoso" que te diga el navegador.

## Stripe (recomendado para empezar: test mode gratis, sin tarjeta)
```bash
bun add stripe
```
Claves: `pk_test_…` (pública, va al front) · `sk_test_…` (secreta, solo back) — en `.env`, nunca en git.

### Checkout (la vía rápida y segura)
```ts
import Stripe from "stripe"
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!)

.post("/checkout", async ({ body, userId }) => {
  const session = await stripe.checkout.sessions.create({
    mode: "payment",
    line_items: [{ price_data: { currency: "usd", product_data: { name: body.title }, unit_amount: body.amountCents }, quantity: 1 }],
    success_url: `${process.env.WEB_URL}/gracias?session_id={CHECKOUT_SESSION_ID}`,
    cancel_url: `${process.env.WEB_URL}/cancelado`,
    metadata: { userId, orderRef: body.orderRef },
    idempotencyKey: crypto.randomUUID(),          // ← anti doble cobro (ver [[21 - Sistemas Distribuidos y Resiliencia]])
  })
  return { url: session.url }                       // el front redirige ahí
}, { body: CheckoutSchema })
```

### Webhook: la fuente de verdad (verificación manual HMAC)
Stripe firma con esquema `t=timestamp,v1=hexhash` sobre `${ts}.${rawBody}`:
```ts
import { createHmac, timingSafeEqual } from "node:crypto"

.post("/webhooks/stripe", async ({ request, set }) => {
  const raw = await request.text()                  // ¡body CRUDO, no parseado!
  const sigHeader = request.headers.get("stripe-signature") ?? ""
  const result = await handleStripeWebhook(raw, sigHeader)
  if (!result.ok && result.status) set.status = result.status
  return result
})

interface StripeWebhookResult { ok: boolean; status?: number }

async function handleStripeWebhook(raw: string, header: string): Promise<StripeWebhookResult> {
  const parts: Record<string, string> = Object.fromEntries(
    header.split(",").map((p) => p.split("=") as [string, string]),
  )
  const ts = parts.t
  const v1 = parts.v1
  if (!ts || !v1 || Math.abs(Date.now() / 1000 - Number(ts)) > 300)
    return { status: 401, ok: false }
  const expected = createHmac("sha256", process.env.STRIPE_WEBHOOK_SECRET!)
    .update(`${ts}.${raw}`).digest("hex")
  const a = Buffer.from(v1), b = Buffer.from(expected)
  if (a.length !== b.length || !timingSafeEqual(a, b))
    return { status: 401, ok: false }

  const event = JSON.parse(raw) as {
    type?: string
    data?: { object?: { metadata?: { orderRef?: string } } }
  }
  if (event.type === "checkout.session.completed") {
    // marca la orden como pagada por metadata.orderRef — IDEMPOTENTE (webhooks llegan 2+ veces)
    await markOrderPaid(event.data?.object?.metadata?.orderRef ?? "")
  }
  return { ok: true }
}
```
> [!warning] En Elysia el SDK hace esto por ti (`stripe.webhooks.constructEvent(raw, sig, secret)`),
> pero entender el HMAC a mano te salva cuando el SDK no está. Úsalo con body crudo siempre.

### PaymentIntents (si quieres cobrar sin Checkout alojado)
1. Creas `paymentIntents.create({ amount, currency, metadata })` en el back.
2. El front confirma con la tarjeta usando la librería de Stripe (`confirmCardPayment`).
3. Igual confirmas el éxito **por webhook** (`payment_intent.succeeded`), nunca por el callback del front.

### Probar sin gastar (test mode)
- Claves `sk_test_…` + tarjetas de prueba (`4242 4242 4242 4242`, cualquier fecha/CVC).
- `stripe listen --forward-to localhost:3000/webhooks/stripe` reenvía webhooks reales de test a tu dev local (necesita el CLI de Stripe).

## Alternativas según región/producto
| Proveedor | Fuerte en | Empieza por |
|---|---|---|
| **MercadoPago** | LatAm (Argentina/México/…) | Checkout Pro: creas una *preference* (`POST /checkout/preferences`, Bearer token) con `items`, `back_urls` y `notification_url` (tu webhook); el pago se confirma por la notificación + consulta de estado a la API |
| **PayPal** | Internacional clásico | Órdenes: token OAuth2 client-credentials → `POST /v2/checkout/orders` → el usuario aprueba → `POST /v2/checkout/orders/:id/capture` |
| **Lemon Squeezy** | Productos digitales/membresías | Checkout hosteado + licencias por email; ideal si vendes software/cursos |

> [!note] Webhooks de terceros
> Cada proveedor firma distinto (MercadoPago usa manifiesto `id:…;request-id:…;ts:…;` con HMAC-SHA256;
> PayPal valida por su API de verificación de firmas). **Usa siempre su verificador oficial**
> sobre el body crudo — no inventes el esquema. Ver [28 - Integraciones y Webhooks](<28 - Integraciones y Webhooks.md>).

## Checklist de pagos que no muerde
- [ ] Montos calculados **en el servidor** desde tu DB, jamás el `amount` que mande el cliente
- [ ] Webhook verificado (firma + timestamp) e **idempotente** (dedupe por event id)
- [ ] `Idempotency-Key` en los POST de cobro
- [ ] Claves secretas solo en `.env` del servidor; la pública (`pk_`) puede ir al front
- [ ] Reembolsos como operaciones separadas auditables (quién, cuándo, por qué id de pago)

Siguiente → [30 - Verificacion por Codigo y Token](<30 - Verificacion por Codigo y Token.md>)
