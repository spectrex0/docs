---
tags: [tokyo-blue/devstack, gratis, hosting, sin-tarjeta]
created: 2026-12-10
---
# 13 — Servicios GRATIS sin tarjeta (para arrancar a $0)

> [!warning] Lee esto primero
> Los tiers gratuitos **cambian sin avisar**: verifica la página de pricing
> el día que te registres. Esta lista es la foto práctica para *empezar*
> (devs, demos, CTFs, proyectos personales) sin meter tarjeta en ningún sitio.
> Lo que **sí pide tarjeta** va marcado al final para que no pierdas el tiempo.

## ☁️ Hosting / computación (sin tarjeta)
| Servicio | Gratis que da | Límite honesto | Uso en este stack |
|---|---|---|---|
| **Cloudflare Workers** | 100k req/día, cron triggers | CPU-time por request limitado | APIs chicas en el borde, cron gratis |
| **Cloudflare Pages** | Sitios/SPA ilimitados (builds) | — | Tu front Vite (`dist/`) |
| **Vercel Hobby** | Fronts + funciones serverless | Uso personal/justo | Alternativa de front (cuenta personal) |
| **Netlify** | Front + funciones | 100 GB bandwidth/mes aprox. | Alternativa a Pages |
| **Render (free web)** | Web service gratis | **Se duerme** tras inactividad (~50s de arranque) | Demo de API Elysia cuando no hay VPS |
| **Deno Deploy** | Edge JS/TS gratis | Recursos por request | Proyectos Deno/edge (no es Bun, ojo) |
| **Tu propia laptop + Cloudflare Tunnel** | HTTPS público $0 | Tu PC debe estar encendida | **La joya**: API en casa sin VPS (abajo) |

## 🗄️ Datos y almacenamiento (sin tarjeta)
| Servicio | Gratis | Nota |
|---|---|---|
| **MongoDB Atlas M0** | 512 MB, forever-free | **El de esta guía.** Sin tarjeta. Whitelist de IP en Network Access |
| **Cloudflare D1 / KV / R2** | D1 5 GB, KV 100k lecturas/día, R2 10 GB (sin egress fees) | Key-value/SQLite edge si algún día dejas Mongo |
| **Supabase (free)** | Postgres 500 MB + Auth + Storage 1 GB | Proyecto pausa tras ~1 semana sin uso; otra ruta si te pasas a Postgres |
| **Neon (free)** | Postgres serverless | Igual: alternativa Postgres, no Mongo |
| **Upstash Redis (free)** | Comandos/día limitados, tier gratis | Rate-limit distribuido + colas ([14 - Mongo Avanzado Jobs y Observabilidad](<14 - Mongo Avanzado Jobs y Observabilidad.md>)) |
| **DuckDNS** | Subdominio gratis `*.duckdns.org` | Para darle nombre estable a tu casa/túnel |

## 📧 Email, 🔭 errores y ⏰ monitoreo (sin tarjeta)
| Servicio | Gratis | Para qué |
|---|---|---|
| **Resend** | ~3.000 emails/mes | Transaccionales reales (confirma, reset…) |
| **Brevo** | ~300 emails/día | Alternativa SMTP/API |
| **Mailtrap / Ethereal** | Sandbox en dev | Probar emails sin enviar nada real |
| **Sentry (Developer)** | ~5k eventos/mes | Errores en producción sin pagar |
| **UptimeRobot** | 50 monitores (5 min) | Avisarte si tu API se cae |
| **GitHub Actions** | Minutos gratis (más en públicos) | CI de [10 - Despliegue y DevOps](<10 - Despliegue y DevOps.md>) + cron vía `schedule:` |

## 🔑 Auth y SaaS utilizables gratis
- **Better Auth (self-hosted)** — librería open source: la corres en tu API,
  costo $0. Es la opción “gratis de verdad” si no quieres depender de un SaaS.
- **Clerk free tier** — auth gestionado con plan gratis (límites de MAUs);
  solo si quieres delegar OAuth/passkeys sin mantener código.

## 🚫 Piden tarjeta (evitar al empezar)
| Servicio | Por qué |
|---|---|
| **Fly.io** | Exige tarjeta prepago cargada; el “trial” engaña |
| **Railway** | Trial con tarjeta; luego paga por uso |
| **Oracle Cloud Always Free** | Pide tarjeta de verificación (y cupos volando) |
| **AWS / GCP / Azure** | Tarjeta siempre; el crédito inicial caduca |
| **Heroku** | Sin free tier desde 2022 |

## 🪄 La receta $0 completa (tu stack entero gratis)

**Opción 1 — Todo en casa (mi favorita para ti):**
1. Mongo local (Docker) en dev **o** Atlas M0 para demo permanente.
2. API: `bun build --compile apps/api/src/index.ts --outfile server` corriendo como servicio en tu laptop (tienes además el guardián cuidando la RAM).
3. HTTPS público sin VPS ni puertos abiertos:
   ```bash
   # instalas cloudflared una vez (apt o binario oficial)
   cloudflared tunnel --url http://localhost:3000        # URL temporal al instante
   # URL estable: túnel nombrado + dominio propio en Cloudflare DNS
   # (truco $0: subdominio DuckDNS → CNAME en Cloudflare → túnel)
   cloudflared tunnel login
   cloudflared tunnel create tokyo-home
   cloudflared tunnel route dns tokyo-home api.tudominio.com
   cloudflared tunnel run --url http://localhost:3000 tokyo-home
   ```
4. Front: `dist/` de Vite en **Cloudflare Pages** (gratis), apuntando a la URL del túnel.
5. Cron gratis: Cloudflare Workers Cron o GitHub Actions `schedule:` pegándole a tu endpoint `/cron` con header secreto.
6. Email con Resend (free) y errores con Sentry (free). **Total: $0** (solo pagas luz de tu laptop ya encendida).

**Opción 2 — Todo en la nube free:**
Pages/Vercel (front) + Render free o Deno Deploy (API) + Atlas M0 (datos) + Upstash (Redis si lo necesitas).
Aviso: Render free *duerme* (arranque lento tras idle) — perfecto para demos/CTF, no para producción seria con usuarios esperando.

> [!danger] Trampas a evitar
> - Atlas con whitelist `0.0.0.0/0` permanente: solo para prototipos con datos de juguete.
> - Datos reales de clientes en tiers gratis sin backup: programa `mongodump` a R2/CF aunque sea manual semanal.
> - Los free tiers pausan/borran recursos por inactividad (Supabase/Render): no son tu única copia de nada importante.

Volver al índice → [00 - MOC Backend Frontend](<00 - MOC Backend Frontend.md>)
