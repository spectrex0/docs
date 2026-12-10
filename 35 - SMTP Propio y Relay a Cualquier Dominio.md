---
tags: [tokyo-blue/devstack, smtp, correo, self-hosted]
created: 2026-12-10
---
# 35 — SMTP propio: servidor y relay a cualquier dominio

> [!abstract] Enviar a Gmail/Outlook/lo que sea con TU servidor
> Tres niveles: **dev local** (capturar sin enviar), **relay moderno**
> (docker-mailserver) y **Postfix+DKIM clásico**. La clave no es el software:
> es IP limpia + PTR + SPF/DKIM/DMARC alineados.

## La verdad incómoda primero
- Cualquiera puede *hablar* SMTP a cualquier dominio; que **entregue en bandeja de entrada** depende de tu reputación:
  - **PTR/rDNS** de tu IP apuntando a tu host de correo (lo pone tu VPS: ticket/panel).
  - **SPF + DKIM firmando + DMARC alineado** (ver registros en [31 - Enviadores de Correo y Plantillas](<31 - Enviadores de Correo y Plantillas.md>)).
  - **Puerto 25 saliente abierto** en tu VPS (muchos proveedores lo bloquean por defecto: pídelo/abre ticket si aplica).
  - IP sin historial de spam: una IP de VPS recién quemada también cae a spam; la reputación se calienta enviando gradual.
- Para volumen bajo/medio con usuarios reales, un proveedor ([31 - Enviadores de Correo y Plantillas](<31 - Enviadores de Correo y Plantillas.md>)) entrega mejor desde el día 1. El SMTP propio gana en **costo/volumen/control** cuando lo operas bien.

## Nivel 0 — Dev local: Mailpit (captura todo, no envía nada fuera)
Perfecto para probar tu app sin tocar correo real: todo lo que tu app “envía” queda en una bandeja web local.
```yaml
services:
  mailpit:
    image: axllent/mailpit
    ports: ["1025:1025", "8025:8025"]   # SMTP :1025 · UI :8025
```
```ts
// en tu .env de desarrollo, apunta tu transporte ahí:
SMTP_HOST=localhost SMTP_PORT=1025 SMTP_SECURE=false
```
Tu API con Nodemailer/Resend-fake apunta a `localhost:1025` con `secure: false` y sin auth:
ves el correo en `http://localhost:8025` como si fuera real (headers incluidos).

## Nivel 1 — docker-mailserver (todo-en-uno en un VPS)
Proyecto maduro (`ghcr.io/docker-mailserver/docker-mailserver`): Postfix + Dovecot + DKIM/SPF/DMARC **y** antispam si lo activas.
```yaml
services:
  mailserver:
    image: ghcr.io/docker-mailserver/docker-mailserver:latest
    hostname: mail.tudominio.com
    ports: ["25:25", "587:587", "993:993", "465:465"]
    environment:
      OVERRIDE_HOSTNAME: mail.tudominio.com
      ENABLE_CLAMAV: 0          # opcional; consume RAM (en 8GB apágalo al inicio)
      ENABLE_SPAMASSASSIN: 1
      ONE_DIR: 1
    volumes: ["mail-data:/var/mail", "mail-state:/var/mail-state", "mail-logs:/var/log/mail"]
    cap_add: [NET_ADMIN]
volumes: { mail-data: {}, mail-state: {}, mail-logs: {} }
```
Primeras claves (el contenedor ya trae herramienta `setup`):
```bash
docker compose up -d mailserver
docker exec <contenedor> setup email add no-reply@tudominio.com 'ClaveLargaSegura!'
docker exec <contenedor> setup config dkim keysize 2048   # genera DKIM; copia las claves DNS que imprime
```
DNS a publicar (valores del panel de `setup`): MX → `mail.tudominio.com`, SPF TXT, DKIM TXT/CNAME del selector, DMARC TXT, y **PTR** pedido a tu VPS apuntando a `mail.tudominio.com`.

## Nivel 2 — Postfix + OpenDKIM clásico (Debian, control total)
```bash
sudo apt install postfix opendkim opendkim-tools
sudo postconf -e 'myhostname = mail.tudominio.com'
sudo postconf -e 'mynetworks = 127.0.0.0/8 [::1]/128'
sudo postconf -e 'smtpd_tls_security_level = may'
sudo postconf -e 'milter_default_action = accept'
sudo postconf -e 'smtpd_milters = inet:localhost:8891'
sudo postconf -e 'non_smtpd_milters = inet:localhost:8891'
```
DKIM con OpenDKIM:
```bash
sudo mkdir -p /etc/opendkim/keys/tudominio.com
sudo opendkim-genkey -s selector1 -d tudominio.com -D /etc/opendkim/keys/tudominio.com
# Publica selector1._domainkey TXT en DNS con la clave pública impresa en el .txt generado.
sudo systemctl restart opendkim postfix
```
> [!warning] Relay abierto = muerte súbita
> Tu Postfix jamás debe relevar sin autenticar. Submission solo por puerto **587 + SASL**
> (configura Dovecot o `smtpd_sasl_type` según tu stack) y `mynetworks` limitado a loopback
> para envío local. Prueba tu servidor desde fuera: si acepta relay sin auth, ciérralo ya.

## Comprobar que puedes salir (antes de culpar al DNS)
```bash
# ¿Tu VPS permite salir por el 25? (prueba contra un servidor blando)
nc -vz gmail-smtp-in.l.google.com 25
# ¿Hablas SMTP sin trabarte?
printf 'EHLO mail.tudominio.com\r\nQUIT\r\n' | nc mail.tudominio.com 25
# Envía un correo de prueba con swaks (apt install swaks)
swaks --server mail.tudominio.com --from no-reply@tudominio.com --to tu-correo@gmail.com \
  --subject "prueba tokyo" --body "hola"
```
Y el veredicto real: abre ese correo en Gmail → “Mostrar original” → busca
`SPF: PASS` · `DKIM: PASS` · `DMARC: PASS` **y alineación** con tu dominio From.

## Relay inteligente (cuando el 25 está bloqueado en tu VPS)
Si tu proveedor no abre salida 25, no pelees: configura Postfix para relevar
authenticado contra SES/Postmark/Resend-SMTP (`relayhost` + SASL) y quédate
con el control de colas/datos sin el dolor de la reputación de IP. Es la
salida pragmática el 90% de las veces.

## Cuándo elegir qué
| Caso | Elección |
|---|---|
| Desarrollo/tests | **Mailpit** local (arriba) |
| Producto con usuarios reales, volumen bajo | Proveedor (Resend/Brevo/SES) — [31 - Enviadores de Correo y Plantillas](<31 - Enviadores de Correo y Plantillas.md>) |
| Volumen alto / costo por correo manda | SES o tu docker-mailserver con IP dedicada y reputación propia |
| Control total / datos sensibles nunca salen de tu infra | Postfix+DKIM propio con PTR y DNS bien puestos |

Volver al índice → [00 - MOC Backend Frontend](<00 - MOC Backend Frontend.md>)
