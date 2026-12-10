---
tags: [tokyo-blue/devstack, integraciones, apis]
created: 2026-12-10
---
# 32 — Integraciones SaaS y APIs externas

> [!abstract] Consumir servicios ajenos sin que te rompan el día
> Cliente HTTP resiliente (timeout + reintentos), OAuth client-credentials
> para APIs de Google/servicios, SMS/WhatsApp y automatización con n8n.

## El cliente externo correcto (timeout siempre, reintento con cabeza)
```ts
// lib/http.ts — úsalo para Stripe-fijo?, Resend, Twilio, Maps, IA…
export async function fetchJson(url: string, init: RequestInit = {}, tries = 3) {
  let lastErr: unknown
  for (let i = 0; i < tries; i++) {
    try {
      const res = await fetch(url, { ...init, signal: AbortSignal.timeout(10_000) })
      if (res.status === 429 || res.status >= 500) throw new Error(`HTTP ${res.status}`)
      return res
    } catch (e) {
      lastErr = e
      await Bun.sleep(300 * 2 ** i + Math.random() * 150)   // backoff + jitter ([[21 - Sistemas Distribuidos y Resiliencia]])
    }
  }
  throw lastErr
}
```
- Respeta el header `Retry-After` en 429 si el proveedor lo manda (sleep ese tiempo en vez del backoff).
- Claves **solo** en `.env` del servidor; el front jamás llama directo a APIs con secreto.

## OAuth2 client-credentials (APIs de Google y similares)
Muchos SaaS no usan API key: cambias *tu* `client_id/secret` por un access token temporal.
```ts
let cached: { token: string; exp: number } | null = null

async function googleToken() {
  if (cached && Date.now() < cached.exp - 60_000) return cached.token
  const body = new URLSearchParams({
    grant_type: "client_credentials",
    client_id: process.env.GOOGLE_CLIENT_ID!,
    client_secret: process.env.GOOGLE_CLIENT_SECRET!,
  })
  const res = await fetch("https://oauth2.googleapis.com/token", {
    method: "POST",
    headers: { "content-type": "application/x-www-form-urlencoded" },
    body,
  })
  const json = (await res.json()) as { access_token: string; expires_in: number }
  cached = { token: json.access_token, exp: Date.now() + json.expires_in * 1000 }
  return cached.token
}
// uso: fetch(url, { headers: { Authorization: `Bearer ${await googleToken()}` } })
```
> [!tip] Patrón generalizable
> Cambia endpoint/credenciales y el esqueleto es el mismo para cualquier
> proveedor OAuth2 de servidor a servidor. Cachea siempre el token con margen de expiración.

## SMS y WhatsApp (Twilio / Meta Cloud API)
```ts
// Twilio: Basic auth SID:TOKEN, body form-encoded
const auth = Buffer.from(`${process.env.TWILIO_SID}:${process.env.TWILIO_TOKEN}`).toString("base64")
await fetch(`https://api.twilio.com/2010-04-01/Accounts/${process.env.TWILIO_SID}/Messages.json`, {
  method: "POST",
  headers: { Authorization: `Basic ${auth}`, "content-type": "application/x-www-form-urlencoded" },
  body: new URLSearchParams({ From: process.env.TWILIO_FROM!, To: to, Body: `Tu código: ${code}` }),
})
```
- WhatsApp Cloud API (Meta): endpoint `https://graph.facebook.com/<VERSION>/​<phone-number-id>/messages`
  con `Authorization: Bearer <token>` y JSON `{ messaging_product: "whatsapp", to, type: "text", text: { body } }`.
  Requiere app en Meta for Developers + número registrado: haz esa parte en su panel y aquí solo pegas el fetch.
- Úsalos con la misma disciplina OTP de [30 - Verificacion por Codigo y Token](<30 - Verificacion por Codigo y Token.md>): código hasheado, 5 intentos, 10 min.

## Automatización con n8n (self-host, $0 de licencia)
```env
# docker-compose (fragmento)
  n8n:
    image: docker.n8n.io/n8nio/n8n
    ports: ["5678:5678"]
    volumes: ["n8n-data:/home/node/.n8n"]
```
- n8n se conecta a *tus* webhooks entrantes ([28 - Integraciones y Webhooks](<28 - Integraciones y Webhooks.md>)) y a tus APIs con headers/API keys.
- Para disparos desde tu app: `fetch` normal a la URL de webhook de n8n con su header secreto.
- Alternativas SaaS sin código (Zapier/Make): útiles para demos rápidas; el costo aparece al crecer el volumen.

## Checklist al integrar cualquier servicio
- [ ] Clave en `.env` del servidor, con nombre por proveedor (`STRIPE_SECRET_KEY`, `TWILIO_TOKEN`…)
- [ ] Timeout en cada llamada saliente (`AbortSignal.timeout`)
- [ ] Reintentos solo donde es seguro (GETs e idempotentes), con backoff + jitter
- [ ] Webhook de retorno verificado si el proveedor lo firma ([28 - Integraciones y Webhooks](<28 - Integraciones y Webhooks.md>))
- [ ] Costo conocido: revisa el free tier/límites el día que integras ([13 - Servicios Gratis sin Tarjeta](<13 - Servicios Gratis sin Tarjeta.md>))

Siguiente → [33 - Busqueda Mapas Storage y Analytics](<33 - Busqueda Mapas Storage y Analytics.md>)
