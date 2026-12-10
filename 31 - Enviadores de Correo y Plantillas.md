---
tags: [tokyo-blue/devstack, email, resend]
created: 2026-12-10
---
# 31 — Enviadores de correo y plantillas

> [!abstract] Correo transaccional sin sufrir SMTP
> Resend por API (tmpl en código), Brevo como alternativa, SMTP con Nodemailer
> para lo propio, y las tres cabeceras DNS que separan “llegó a spam” de “llegó a bandeja”.

## Resend (recomendado para empezar: free tier sin tarjeta)
```bash
bun add resend   # o fetch directo como en la nota 20 — el SDK es comodidad, no magia
```
```ts
import { Resend } from "resend"
const resend = new Resend(process.env.RESEND_API_KEY!)

export async function sendMail(to: string, subject: string, text: string, html?: string) {
  const { error } = await resend.emails.send({
    from: "TOKYO BLUE <no-reply@tudominio.com>",
    to, subject, text, html,
  })
  if (error) throw new Error(`resend: ${error.message}`)
}
```
Fetch directo (sin SDK, el que ya vimos en [20 - Producto Real Uploads Email y Versionado](<20 - Producto Real Uploads Email y Versionado.md>)): mismo endpoint `POST https://api.resend.com/emails` con `Authorization: Bearer $RESEND_API_KEY`. Elige uno y sé consistente.

## Brevo (SMTP o API, plan free diario)
- API HTTP: `POST https://api.brevo.com/v3/smtp/email`, header `api-key: $BREVO_API_KEY`, body `{ sender: { email, name }, to: [{email}], subject, textContent, htmlContent }`.
- Útil si además quieres campañas/newsletter en el mismo proveedor.

## SMTP propio con Nodemailer (cuando ya tienes servidor de correo)
```bash
bun add nodemailer
bun add -d @types/nodemailer
```
```ts
import nodemailer from "nodemailer"
const transport = nodemailer.createTransport({
  host: process.env.SMTP_HOST, port: Number(process.env.SMTP_PORT ?? 587),
  auth: { user: process.env.SMTP_USER, pass: process.env.SMTP_PASS },
})
await transport.sendMail({ from: "no-reply@tudominio.com", to, subject, text, html })
```
En Bun, Nodemailer funciona; para colas de alto volumen ajústale pool (`pool: true`).

## Plantillas simples (funciones TS, sin motor de templates)
```ts
// lib/mail/templates.ts
export function welcomeEmail(name: string, url: string) {
  const text = `Hola ${name},\n\nConfirma tu cuenta (1 h): ${url}`
  const html = `<p>Hola <strong>${escapeHtml(name)}</strong>,</p>
<p><a href="${url}">Confirmar mi cuenta</a> (1 hora)</p>`
  return { subject: "Bienvenido a TOKYO BLUE", text, html }
}
function escapeHtml(s: string) {
  return s.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;")
}
```
> [!danger] HTML de usuario en plantillas
> Todo dato de usuario que entre a una plantilla se escapa (como arriba) o el
> nombre/invoice de alguien se convierte en XSS dentro del correo.

## Entregabilidad: las 3 DNS que importan (SPF, DKIM, DMARC)
- **SPF** (TXT): quién puede enviar por tu dominio — lo da tu proveedor (Resend/Brevo te dan el valor exacto).
- **DKIM** (TXT/CNAME): firma criptográfica del correo — activación en 1 clic en Resend/Brevo.
- **DMARC** (TXT `_dmarc.tudominio.com`): arranca en `p=quarantine;` y deja `rua=` con tu buzón de reportes.
Sin estos tres registros, Gmail manda a spam aunque el contenido sea perfecto.

## Dev sin enviar correos reales
- **Mailtrap (free):** bandeja virtual para desarrollo (`host: sandbox.smtp.mailtrap.io`).
- **Ethereal (nodemailer)**: buzón falso instantáneo — `createTestAccount()` te da credenciales desechables preciosas para probar.
- En CI: nunca dependas de un envío real; mockea `sendMail` ([18 - Testing Avanzado y CICD](<18 - Testing Avanzado y CICD.md>)).

## Reintentos inteligentes
- Cola con backoff exponencial para correos no urgentes (ver colas en [14 - Mongo Avanzado Jobs y Observabilidad](<14 - Mongo Avanzado Jobs y Observabilidad.md>)).
- Guarda en DB el envío (plantilla, destinatario, estado) — cuando un usuario dice “no me llegó”, tú tienes evidencia.

Siguiente → [32 - Integraciones SaaS y APIs Externas](<32 - Integraciones SaaS y APIs Externas.md>)
