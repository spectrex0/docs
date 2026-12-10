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

export async function sendMailSmtp(to: string, subject: string, text: string, html?: string) {
  const transport = nodemailer.createTransport({
    host: process.env.SMTP_HOST,
    port: Number(process.env.SMTP_PORT ?? 587),
    secure: false,
    auth: { user: process.env.SMTP_USER, pass: process.env.SMTP_PASS },
  })
  await transport.sendMail({ from: "no-reply@tudominio.com", to, subject, text, html })
}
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

## Más proveedores (comparativa rápida)
| Proveedor | Cómo se usa | Free / costo al arrancar | ¿Tarjeta? | Ideal para |
|---|---|---|---|---|
| **Resend** | API/SDK | Free tier (~3k/mes) | No (los precios cambian: verifica) | Transaccional moderno, DX excelente |
| **Brevo** | API + SMTP | Free diario (300/día aprox.) | No | Transaccional + marketing en uno |
| **SendGrid** | API/SMTP | Free limitado por día | Revisa al registrarte | Volumen + estadísticas |
| **Mailgun** | API/SMTP | Trial | Revisa al registrarte | Routing entrante (rutas a tu app) |
| **Postmark** | API/SMTP | Trial, luego por volumen | Revisa al registrarte | Entregabilidad premium |
| **Amazon SES** | API/SMTP | Muy barato por correo | Sí (cuenta AWS) | Volumen grande a costo mínimo |
| **Gmail SMTP** | SMTP + App Password | Tu cuenta (límite bajo, uso personal) | N/A | Prototipos y avisos personales |
| **Tu SMTP propio** | Postfix/Docker ([35 - SMTP Propio y Relay a Cualquier Dominio](<35 - SMTP Propio y Relay a Cualquier Dominio.md>)) | $0 software (tu servidor) | N/A | Volumen/control total con IP limpia |

> [!warning] Precios y tarjetas
> Los tiers gratuitos **cambian sin aviso**: confirma en la página de pricing
> el día del registro qué incluye el plan free y si pide tarjeta. El detalle
> $0 completo está en [13 - Servicios Gratis sin Tarjeta](<13 - Servicios Gratis sin Tarjeta.md>).

### Brevo por API (fetch directo)
```ts
export async function sendBrevo(to: string, subject: string, text: string, html?: string) {
  const res = await fetch("https://api.brevo.com/v3/smtp/email", {
    method: "POST",
    headers: { "api-key": process.env.BREVO_API_KEY!, "content-type": "application/json" },
    body: JSON.stringify({
      sender: { email: "no-reply@tudominio.com", name: "TOKYO BLUE" },
      to: [{ email: to }], subject, textContent: text, htmlContent: html,
    }),
  })
  if (!res.ok) throw new Error(`brevo ${res.status}: ${await res.text()}`)
}
```

### SendGrid por API
```ts
export async function sendSendGrid(to: string, subject: string, text: string) {
  const res = await fetch("https://api.sendgrid.com/v3/mail/send", {
    method: "POST",
    headers: { Authorization: `Bearer ${process.env.SENDGRID_API_KEY}`, "content-type": "application/json" },
    body: JSON.stringify({
      personalizations: [{ to: [{ email: to }] }],
      from: { email: "no-reply@tudominio.com" },
      subject, content: [{ type: "text/plain", value: text }],
    }),
  })
  if (!res.ok) throw new Error(`sendgrid ${res.status}: ${await res.text()}`)
}
```

### Amazon SES por SDK v2
```bash
bun add @aws-sdk/client-sesv2
```
```ts
import { SESv2Client, SendEmailCommand } from "@aws-sdk/client-sesv2"

const ses = new SESv2Client({ region: process.env.AWS_REGION ?? "us-east-1" })

export async function sendSes(to: string, subject: string, text: string) {
  await ses.send(new SendEmailCommand({
    FromEmailAddress: "no-reply@tudominio.com",
    Destination: { ToAddresses: [to] },
    Content: { Simple: { Subject: { Data: subject }, Body: { Text: { Data: text } } } },
  }))
}
```

### Gmail SMTP con App Password (personal/prototipo, no SaaS)
Requiere 2FA en la cuenta + **contraseña de aplicación** (Google Account → Seguridad → Contraseñas de aplicación).
```ts
import nodemailer from "nodemailer"

export async function sendGmail(to: string, subject: string, text: string) {
  const transport = nodemailer.createTransport({
    host: "smtp.gmail.com", port: 587, secure: false,
    auth: { user: process.env.GMAIL_USER!, pass: process.env.GMAIL_APP_PASSWORD! },
  })
  await transport.sendMail({ from: process.env.GMAIL_USER, to, subject, text })
}
```
> [!caution] Límites y normas
> Gmail personal tiene envío limitado (~500/día) y no es para productos con usuarios:
> para SaaS serio usa un proveedor de la tabla o tu SMTP propio (nota 35).

**La vía $0 que mejor llega a bandeja para uso personal/prototipo: Gmail SMTP directo.**
Al salir autenticado como *tu* cuenta, Gmail firma DKIM con `d=gmail.com` y pasa
SPF/DMARC alineado → bandeja de entrada, no spam. Requiere: (1) 2FA activado en tu
cuenta de Google y (2) una **contraseña de aplicación** de 16 caracteres
(myaccount.google.com/apppasswords). Con el snippet `sendGmail` de arriba,
mapea tu `.env` así (mismos nombres que ya usas):

```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
LOGIN=tu-correo@gmail.com
SMTP_KEY=tu-contraseña-de-aplicacion-de-16-caracteres
MAIL_FROM=tu-correo@gmail.com
```

> [!note] Resend en modo test (sin dominio verificado)
> Con el plan gratis puedes enviar **solo a tu propio correo** desde
> `onboarding@resend.dev` creando antes tu API key en resend.com.
> Perfecto para probar en serio; para enviar a cualquiera necesitas dominio autenticado.

### Brevo por SMTP (LOGIN + SMTP_KEY, *no* `accessToken`)
Brevo usa **dos credenciales distintas** según la vía:
- **SMTP** (`smtp-relay.brevo.com`): usuario = tu **LOGIN** de Brevo (`...@smtp-brevo.com`) y contraseña = tu **SMTP_KEY**. Nada de `accessToken` (eso es OAuth2 de Gmail, no Brevo).
- **API HTTP**: tu **API key** en el header `api-key` (el snippet `sendBrevo` de arriba). No mezcles una con la otra.

```bash
bun add nodemailer
bun add -d @types/nodemailer
```
```ts
import nodemailer from "nodemailer"
// En Bun, .env se carga solo: no necesitas dotenv.

export async function sendMailBrevoSmtp(to: string, subject: string, text: string, html?: string) {
  const transport = nodemailer.createTransport({
    host: process.env.SMTP_HOST ?? "smtp-relay.brevo.com",
    port: Number(process.env.SMTP_PORT ?? 587),
    secure: false,
    auth: { user: process.env.LOGIN, pass: process.env.SMTP_KEY },
  })
  await transport.sendMail({
    from: process.env.MAIL_FROM ?? "no-reply@tudominio.com",  // remitente verificado en Brevo
    to, subject, text, html,
  })
}
```
> [!warning] Remitente verificado y secretos
> El `from` debe ser un remitente/dominio verificado en tu panel de Brevo o el envío es rechazado.
> Si pegaste tus claves en un chat, repo o captura: **revócalas y regenera ambas** (API key y SMTP key) en Brevo antes de seguir.

## Trucos de código y entregabilidad

### Adjuntos e imágenes inline (Nodemailer)
```ts
export async function sendInvoiceEmail(to: string, logoPng: Buffer) {
  const transport = nodemailer.createTransport({
    host: process.env.SMTP_HOST,
    port: Number(process.env.SMTP_PORT ?? 587),
    secure: false,
    auth: { user: process.env.SMTP_USER, pass: process.env.SMTP_PASS },
  })
  await transport.sendMail({
    from: "no-reply@tudominio.com",
    to,
    subject: "Tu factura",
    text: "Adjunto tu factura.",
    html: `<p>Hola</p><img src="cid:logo@tokyo" alt="logo">`,
    attachments: [
      { filename: "factura.pdf", path: "./factura.pdf" },              // desde disco
      { filename: "logo.png", content: logoPng, cid: "logo@tokyo" },   // inline por CID
    ],
  })
}
```

### Headers que suman (List-Unsubscribe de 1 clic, Reply-To útil, Message-ID)
```ts
export async function sendWithHeaders(to: string, subject: string, text: string, unsubscribeToken: string) {
  const transport = nodemailer.createTransport({
    host: process.env.SMTP_HOST,
    port: Number(process.env.SMTP_PORT ?? 587),
    secure: false,
    auth: { user: process.env.SMTP_USER, pass: process.env.SMTP_PASS },
  })
  await transport.sendMail({
    from: "no-reply@tudominio.com",
    to, subject, text,
    replyTo: "soporte@tudominio.com",
    headers: {
      "List-Unsubscribe": `<${process.env.WEB_URL}/unsubscribe?token=${unsubscribeToken}>, <mailto:bajas@tudominio.com>`,
      "List-Unsubscribe-Post": "List-Unsubscribe=One-Click",
      "Message-ID": `<${crypto.randomUUID()}@tudominio.com>`,
    },
  })
}
```
En Resend el equivalente va en `headers: { "List-Unsubscribe": "..." }` del payload.

### Registros DNS de ejemplo (pégalos desde el panel de tu proveedor)
| Registro | Ejemplo (ajusta el `include:` a tu proveedor) |
|---|---|
| SPF (TXT en la raíz) | `v=spf1 include:_spf.google.com ~all` |
| DKIM | selector que te da el proveedor: CNAME `selector._domainkey` → destino del panel (Resend/Brevo lo generan) |
| DMARC (`_dmarc.tudominio.com` TXT) | `v=DMARC1; p=quarantine; rua=mailto:dmarc@tudominio.com; adkim=s; aspf=s; fo=1` |
| MX | `10 mail.tudominio.com.` si también *recibes* correo en el dominio |

- **Subdominio de envío separado** (`mail.tudominio.com` o el que dé el proveedor):
  aisla tu reputación transaccional de la de marketing.
- **Alineación:** el `From:` debe salir del mismo dominio que firma DKIM y declara SPF.
- Prueba final siempre: envíate uno a Gmail/Outlook y abre “Mostrar original” → busca `SPF: PASS`, `DKIM: PASS`, `DMARC: PASS`.

Siguiente → [32 - Integraciones SaaS y APIs Externas](<32 - Integraciones SaaS y APIs Externas.md>)
