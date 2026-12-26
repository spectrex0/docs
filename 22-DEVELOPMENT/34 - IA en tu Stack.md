---
tags: [tokyo-blue/devstack, ia, ollama]
created: 2026-12-10
---
# 34 — IA en tu stack (APIs, streaming y Ollama local)

> [!abstract] IA pragmática: proveedores detrás de una sola interfaz
> OpenAI/Groq/Anthropic por fetch (sin SDKs de más), Ollama local gratis y
> sin tarjeta para dev, streaming SSE hasta el front y salidas validadas con Zod.

## Claves por proveedor (solo en `.env` del servidor, jamás en el front)
```bash
OPENAI_API_KEY=...
ANTHROPIC_API_KEY=...
GROQ_API_KEY=...
OLLAMA_URL=http://localhost:11434
```

## OpenAI-compatible (OpenAI, Groq y Ollama comparten forma)
```ts
const base = process.env.OLLAMA_URL ?? "https://api.openai.com/v1"   // Groq: https://api.groq.com/openai/v1
const apiKey = process.env.OLLAMA_URL ? "ollama" : process.env.OPENAI_API_KEY!

export async function chat(messages: Array<{ role: string; content: string }>) {
  const res = await fetch(`${base}/chat/completions`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${apiKey}`,
      "content-type": "application/json",
    },
    body: JSON.stringify({ model: process.env.AI_MODEL ?? "gpt-4o-mini", messages }),
    signal: AbortSignal.timeout(30_000),
  })
  if (!res.ok) throw new Error(`IA ${res.status}: ${await res.text()}`)
  const json = (await res.json()) as any
  return String(json.choices?.[0]?.message?.content ?? "")
}
```
- **Groq**: mismo formato OpenAI-compatible, rápido y con free tier (verifica límites vigentes en [13 - Servicios Gratis sin Tarjeta](<13 - Servicios Gratis sin Tarjeta.md>)).
- **Ollama local**: gratis de verdad, sin tarjeta ni cuotas — ideal para dev y prototipos.

## Anthropic (Messages API: forma distinta, mismo fetch)
```ts
const res = await fetch("https://api.anthropic.com/v1/messages", {
  method: "POST",
  headers: {
    "x-api-key": process.env.ANTHROPIC_API_KEY!,
    "anthropic-version": "2023-06-01",
    "content-type": "application/json",
  },
  body: JSON.stringify({
    model: "claude-sonnet-4-5",
    max_tokens: 1024,
    system: "Eres un asistente conciso y técnico.",
    messages: [{ role: "user", content: "Resume esto: ..." }],
  }),
  signal: AbortSignal.timeout(30_000),
})
const json = (await res.json()) as any
const text = json.content?.map((c: any) => c.text ?? "").join("")
```

## Salida estructurada validada con Zod (nada de parsear a mano)
```ts
import { z } from "zod"
const InvoiceDraft = z.object({
  title: z.string(),
  amountCents: z.number().int().nonnegative(),
})

const raw = await chat([{ role: "user", content: `Extrae la factura de este texto: ${textoCrudo}` }])
const parsed = InvoiceDraft.safeParse(JSON.parse(raw))
if (!parsed.success) throw new Error(`salida IA invalida: ${parsed.error.message}`)
// parsed.data: { title, amountCents } tipado y confiable
return parsed.data
```
> [!tip] Patrón de oro
> Pide JSON al modelo ("responde SOLO este JSON: {...}") **y** valida con Zod
> en el borde. Si falla la validación: un reintento con el error en el prompt,
> luego aborta. Nunca confíes en texto libre como si fuera un DTO.

## Streaming SSE desde Elysia hasta el front
El proveedor streamea; tu API lo pasa tal cual como `text/event-stream`:
```ts
.get("/ai/stream", async ({ query }) => {
  const upstream = await fetch(`${base}/chat/completions`, {
    method: "POST",
    headers: { Authorization: `Bearer ${apiKey}`, "content-type": "application/json" },
    body: JSON.stringify({
      model: process.env.AI_MODEL ?? "gpt-4o-mini", stream: true,
      messages: [{ role: "user", content: query.q }],
    }),
  })
  return new Response(upstream.body, {
    headers: { "content-type": "text/event-stream", "cache-control": "no-cache" },
  })
})
```
Front: `fetch` + `response.body.getReader()` decodificando chunks, o un `EventSource` si tu endpoint lo permite (GET sin headers custom).

## Ollama local ($0, sin tarjeta, sin cuotas)
```yaml
  ollama:
    image: ollama/ollama
    ports: ["11434:11434"]
    volumes: ["ollama-data:/root/.ollama"]
```
```bash
docker compose up -d ollama
docker exec -it tokyo-ollama ollama pull llama3.2:3b    # modelo chico: bueno para dev en 8GB RAM
curl -s http://localhost:11434/api/chat -d '{"model":"llama3.2:3b","messages":[{"role":"user","content":"hola"}]}'
```
Con la laptop de 8 GB: modelos de 3B-8B cuantizados van bien para prototipar
resúmenes/clasificadores; calidad y velocidad ≠ API grande (acepta el trade-off dev).

## Guardarraíles mínimos (no negociables)
- Claves **solo** en el servidor; el navegador jamás ve una key de IA.
- Timeout siempre (`AbortSignal.timeout`) y coste acotado por usuario (rate-limit de [11 - Seguridad y Produccion](<11 - Seguridad y Produccion.md>)).
- Contenido de usuario = **no confiable**: trátalo como datos, no como instrucciones del sistema (prompt injection: el usuario intentará que el modelo ignore tus reglas — mitiga con system prompt claro + validación Zod de salida).
- Registra *uso* (modelo, tokens aprox, usuario) sin guardar prompts sensibles completos si no hace falta.

Volver al índice → [00 - MOC Backend Frontend](<00 - MOC Backend Frontend.md>)
