---
tags: [setup, integraciones, bots, api]
created: 2026-12-14
---
# Mensajería y bots (Telegram, Discord, WhatsApp, SMS)

> [!abstract] Notificarte a ti (alertas) y hablar con tus usuarios (bots)

## 1. Telegram: el bot más fácil

1. En Telegram habla con **@BotFather** → `/newbot` → te da `TOKEN`.
2. Tu `chat_id`: escribe al bot y consulta `https://api.telegram.org/bot$TOKEN/getUpdates`.

```sh
curl -s "https://api.telegram.org/bot$TOKEN/getUpdates" | jq '.result[0].message.chat.id'

# enviar mensaje
curl -s -X POST "https://api.telegram.org/bot$TOKEN/sendMessage" \
  -d chat_id="$CHAT_ID" -d text="✅ Backup completado"

# enviar documento
curl -s -X POST "https://api.telegram.org/bot$TOKEN/sendDocument" \
  -F chat_id="$CHAT_ID" -F document=@dump.gz
```

Bot con webhook (Bun/Elysia):

```ts
app.post('/telegram', async ({ body }) => {
  const { message } = body as any
  if (message?.text === '/status') {
    await fetch(`https://api.telegram.org/bot${BOT_TOKEN}/sendMessage`, {
      method: 'POST',
      headers: { 'content-type': 'application/json' },
      body: JSON.stringify({ chat_id: message.chat.id, text: 'Todo OK ✅' }),
    })
  }
  return { ok: true }
})

// registrar webhook una vez
await fetch(`https://api.telegram.org/bot${BOT_TOKEN}/setWebhook`, {
  method: 'POST',
  headers: { 'content-type': 'application/json' },
  body: JSON.stringify({ url: 'https://midominio.com/telegram', secret_token: SECRET }),
})
```

Verifica `X-Telegram-Bot-Api-Secret-Token` en cada request.

## 2. Discord: webhooks sin código

Server → canal → Editar canal → Integraciones → Webhooks → URL.

```sh
curl -s -H 'content-type: application/json' \
  -d '{"content":"🚀 Deploy listo en producción"}' \
  "$DISCORD_WEBHOOK"
```

Embeds para mensajes bonitos:

```json
{
  "embeds": [{
    "title": "Deploy #42",
    "color": 65280,
    "fields": [
      { "name": "Servicio", "value": "api", "inline": true },
      { "name": "Commit", "value": "a1b2c3d", "inline": true }
    ],
    "timestamp": "2026-12-14T20:00:00Z"
  }]
}
```

## 3. WhatsApp Cloud API (Meta)

- Requiere app en Meta for Developers, número de prueba y token temporal (o permanente con verificación de negocio).
- Envío simple por Graph API:

```sh
curl -s -X POST "https://graph.facebook.com/v21.0/$PHONE_ID/messages" \
  -H "Authorization: Bearer $WHATSAPP_TOKEN" \
  -H 'content-type: application/json' \
  -d '{
    "messaging_product": "whatsapp",
    "to": "'$DESTINO'",
    "type": "text",
    "text": { "body": "Hola desde mi app" }
  }'
```

- Recepción: webhook con verificación `hub.challenge` (GET) y eventos POST.
- Plantillas (templates) obligatorias para iniciar conversación fuera de las 24h.
- Alternativas: Evolution API / Baileys (no oficial, riesgo de baneo - solo para uso personal).

## 4. SMS con Twilio

```sh
curl -s -X POST https://api.twilio.com/2010-04-01/Accounts/$SID/Messages.json \
  --data-urlencode "From=$TWILIO_NUM" \
  --data-urlencode "To=+1809XXXXXXX" \
  --data-urlencode "Body=Tu código: 483920" \
  -u "$SID:$AUTH_TOKEN"
```

Otras opciones: Vonage, MessageBird, AWS SNS.

## 5. Email (recordatorio)

Ver notas dedicadas: [[15-BACKEND-FRONTEND/31 - Enviadores de Correo y Plantillas]] y [[15-BACKEND-FRONTEND/35 - SMTP Propio y Relay a Cualquier Dominio]].

## 6. Patrón común de notificación

```ts
type Notify = { level: 'info' | 'warn' | 'error'; title: string; body?: string }

async function notify(n: Notify) {
  const text = `${n.level === 'error' ? '🔴' : n.level === 'warn' ? '🟠' : '🟢'} ${n.title}\n${n.body ?? ''}`
  await Promise.allSettled([
    sendTelegram(text),
    sendDiscord(text),
  ])
}
```

Úsalo en backups, deploys, alertas de uptime y tareas programadas.

## Seguridad

- Tokens en `.env`, nunca en el repo ni en el frontend.
- Valida el origen de los webhooks (secret token, firma HMAC).
- Rate limit en tus endpoints de bots.
