# TOKYO BLUE DEVSTACK

![Bun](https://img.shields.io/badge/Runtime-Bun-000000?style=flat-square)
![TypeScript](https://img.shields.io/badge/Language-TypeScript-3178c6?style=flat-square)
![Elysia](https://img.shields.io/badge/Backend-Elysia.js-5b3df5?style=flat-square)
![MongoDB](https://img.shields.io/badge/DB-MongoDB-47a248?style=flat-square)
![Prisma](https://img.shields.io/badge/ORM-Prisma-2d3748?style=flat-square)
![React](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61dafb?style=flat-square)

> Guía completa **backend + frontend** con un solo stack: **Bun + TypeScript +
> Elysia.js + MongoDB + Prisma**, del “hola mundo” a producción a **$0**
> (con la lista de servicios gratuitos sin tarjeta incluida).
> Escrita en español, con comandos, trucos, integraciones y ejemplos que corren.

Este repo es la copia navegable en GitHub de la sección
**`15-BACKEND-FRONTEND`** de la bóveda Obsidian *TOKYO BLUE OPS*
(los wikilinks `[[…]]` de Obsidian están convertidos a enlaces Markdown para GitHub).

---

## 📑 Contenido

- [El stack de un vistazo](#-el-stack-de-un-vistazo)
- [Ruta de aprendizaje](#-ruta-de-aprendizaje)
- [Quickstart $0 (sin tarjeta)](#-quickstart-0-sin-tarjeta)
- [Cómo usarlo en Obsidian](#️-cómo-usarlo-en-obsidian)
- [Estructura del repo](#-estructura-del-repo)
- [Decisiones del stack](#-decisiones-del-stack)

---

## 🧱 El stack de un vistazo

```mermaid
flowchart LR
    subgraph FE["Frontend · Vite + React + TS"]
        UI["Componentes / Tailwind"]
        RQ["TanStack Query"]
    end
    subgraph BE["Backend · Elysia sobre Bun"]
        API["Rutas + guards + plugins"]
        JWT["JWT / cookies httpOnly"]
    end
    subgraph DATA["Datos"]
        PR["Prisma Client"]
        MG[("MongoDB")]
    end
    SH["packages/shared<br/>Zod schemas + tipos"]
    UI --> RQ
    RQ -->|Eden Treaty tipado| API
    API --> PR --> MG
    API -.valida con.-> SH
    RQ -.mismos schemas.-> SH
    JWT -.protege.-> API
```

La idea central: **un runtime (Bun)**, **un lenguaje (TypeScript)** y
**contratos compartidos (Zod + Eden Treaty)** — el front importa el tipo de
tu API sin escribir el cliente HTTP a mano.

---

## 🗺️ Ruta de aprendizaje

| # | Nota | Qué dominas |
|---|---|---|
| 00 | [MOC Backend Frontend](<00 - MOC Backend Frontend.md>) | Mapa completo, diagrama del sistema y decisiones |
| 01 | [Bun Runtime](<01 - Bun Runtime.md>) | Instalar, correr, paquetes, `--hot`, test, binario único, workspaces |
| 02 | [TypeScript Esencial](<02 - TypeScript Esencial.md>) | `strict` sin dolor, genéricos útiles, `satisfies`, tipos desde Zod |
| 03 | [Elysia.js Backend](<03 - Elysia.js Backend.md>) | Rutas, plugins, auth JWT/cookies, WebSocket, uploads, tests sin red |
| 04 | [MongoDB y Prisma](<04 - MongoDB y Prisma.md>) | Schema correcto para Mongo, límites reales de Prisma, índices, seed |
| 05 | [Frontend React Vite TS](<05 - Frontend React Vite TS.md>) | Vite + Tailwind v4 + shadcn/ui + TanStack Query contra Eden |
| 06 | [Full-Stack Elysia Eden Prisma](<06 - Full-Stack Elysia Eden Prisma.md>) | Monorepo `apps/api` + `apps/web` + `packages/shared`, Docker y deploy |
| 07 | [Trucos y Comandos](<07 - Trucos y Comandos.md>) | Cheat sheets: bun, prisma, mongosh, docker, backups |
| 08 | [Errores Comunes y Debug](<08 - Errores Comunes y Debug.md>) | Síntoma → causa → arreglo |
| 09 | [Testing](<09 - Testing.md>) | Unitarios, integración con `app.handle`, DB de test, Playwright |
| 10 | [Despliegue y DevOps](<10 - Despliegue y DevOps.md>) | Caddy + HTTPS, CI en GitHub Actions, env validado, backups |
| 11 | [Seguridad y Produccion](<11 - Seguridad y Produccion.md>) | Rate-limit, headers, cookies seguras, checklist de hardening |
| 12 | [Expo Mobile y Reusar el Stack](<12 - Expo Mobile y Reusar el Stack.md>) | Mismo back/schemas en React Native: Eden + SecureStore + Metro |
| 13 | [Servicios Gratis sin Tarjeta](<13 - Servicios Gratis sin Tarjeta.md>) | **Todo a $0:** Atlas M0, Pages, Tunnel, Resend… y qué evitar |
| 14 | [Mongo Avanzado Jobs y Observabilidad](<14 - Mongo Avanzado Jobs y Observabilidad.md>) | Agregaciones, transacciones, colas/cron, logs y layout tmux dev |
| 15 | [Arquitectura y Patrones Avanzados](<15 - Arquitectura y Patrones Avanzados.md>) | Capas finas, cursor pagination, soft delete, multi-tenancy |
| 16 | [Auth Avanzada y Autorizacion](<16 - Auth Avanzada y Autorizacion.md>) | RBAC, refresh tokens con rotación, reset seguro, anti-IDOR |
| 17 | [Rendimiento y Escalado](<17 - Rendimiento y Escalado.md>) | Índices ESR, `select`, caché-aside, pools y pruebas de carga |
| 18 | [CICD y Entornos](<18 - CICD y Entornos.md>) | Pipelines con caché, filtros por ruta, GHCR, entornos y rollback |
| 19 | [Observabilidad y Operaciones](<19 - Observabilidad y Operaciones.md>) | Logs con request-id, Sentry, health/ready, métricas y apagado limpio |
| 20 | [Producto Real Uploads Email y Versionado](<20 - Producto Real Uploads Email y Versionado.md>) | Uploads a R2/S3, email con Resend, versionado y feature flags |
| 21 | [Sistemas Distribuidos y Resiliencia](<21 - Sistemas Distribuidos y Resiliencia.md>) | Idempotencia, backoff, circuit breaker, caché y escalado |
| 22 | [Elysia y Bun Avanzado](<22 - Elysia y Bun Avanzado.md>) | Plugins propios, derive/resolve, WS con salas, Bun.spawn y bun:sqlite |
| 23 | [Frontend Avanzado](<23 - Frontend Avanzado.md>) | Optimistic updates, infinite cursor, Zustand vs Query, virtualización, PWA/a11y |
| 24 | [AppSec Practico para Devs](<24 - AppSec Practico para Devs.md>) | Inyección NoSQL, XSS, SSRF, secretos con gitleaks y checklist OWASP |
| 25 | [Testing Avanzado y Calidad](<25 - Testing Avanzado y Calidad.md>) | Type-tests, fast-check, k6, regresión visual y axe |
| 26 | [Proyecto Guiado Capstone](<26 - Proyecto Guiado Capstone.md>) | SaaS de facturas multi-tenant en 6 hitos verificables |
| 27 | [Git y Flujo Pro](<27 - Git y Flujo Pro.md>) | Worktrees, rebase, bisect, conventional commits y plantilla de PR |
| 28 | [Integraciones y Webhooks](<28 - Integraciones y Webhooks.md>) | HMAC saliente, receptor idempotente, API keys hasheadas y rotación |
| 29 | [Pasarelas de Pago](<29 - Pasarelas de Pago.md>) | Stripe Checkout + webhook HMAC, PaymentIntents, MercadoPago/PayPal de un vistazo |
| 30 | [Verificacion por Codigo y Token](<30 - Verificacion por Codigo y Token.md>) | OTP por email, magic links, TOTP 2FA y códigos de respaldo hasheados |
| 31 | [Enviadores de Correo y Plantillas](<31 - Enviadores de Correo y Plantillas.md>) | Resend/Brevo/SendGrid/SES/Gmail SMTP, plantillas, adjuntos y DNS SPF/DKIM/DMARC |
| 32 | [Integraciones SaaS y APIs Externas](<32 - Integraciones SaaS y APIs Externas.md>) | Cliente HTTP resiliente, OAuth client-credentials, SMS/WhatsApp y n8n |
| 33 | [Busqueda Mapas Storage y Analytics](<33 - Busqueda Mapas Storage y Analytics.md>) | Meilisearch, Nominatim/Leaflet, storage S3/MinIO y analytics self-hosted |
| 34 | [IA en tu Stack](<34 - IA en tu Stack.md>) | OpenAI/Anthropic/Groq por fetch, streaming SSE, Ollama local $0 y guardarraíles |
| 35 | [SMTP Propio y Relay a Cualquier Dominio](<35 - SMTP Propio y Relay a Cualquier Dominio.md>) | Mailpit dev, docker-mailserver, Postfix+DKIM, PTR/puerto 25 y relay listo para Gmail/Outlook |
| 36 | [Bases desde Cero Bun TypeScript Elysia](<36 - Bases desde Cero Bun TypeScript Elysia.md>) | Instalar Bun, tsconfig desde cero a mano y primera API Elysia con smoke test |
| 37 | [Bases Mongo Prisma y Frontend](<37 - Bases Mongo Prisma y Frontend.md>) | Docker/Mongo, Prisma a mano (schema+seed) y Vite+Tailwind desde cero |
| 38 | [Verificacion de Base Sana](<38 - Verificacion de Base Sana.md>) | Rutina de 2 min para probar TODO el stack y fallos típicos de primer arranque |
| 15 | [Arquitectura y Patrones Avanzados](<15 - Arquitectura y Patrones Avanzados.md>) | Capas finas, cursor pagination, soft delete, multi-tenancy |
| 16 | [Auth Avanzada y Autorizacion](<16 - Auth Avanzada y Autorizacion.md>) | RBAC, refresh tokens con rotación, reset seguro, anti-IDOR |
| 17 | [Rendimiento y Escalado](<17 - Rendimiento y Escalado.md>) | Índices ESR, `select`, caché-aside, pools y pruebas de carga |
| 18 | [Testing Avanzado y CICD](<18 - Testing Avanzado y CICD.md>) | Factories, mocks, cobertura, Playwright POM y pipeline con caché |
| 19 | [Observabilidad y Operaciones](<19 - Observabilidad y Operaciones.md>) | Logs con request-id, Sentry, health/ready, métricas y apagado limpio |
| 20 | [Producto Real Uploads Email y Versionado](<20 - Producto Real Uploads Email y Versionado.md>) | Uploads a R2/S3, email con Resend, versionado y feature flags |

---

## 💸 Quickstart $0 (sin tarjeta)

El stack entero puede correr y publicarse **gratis** (detalle completo en la nota [13](<13 - Servicios Gratis sin Tarjeta.md>)):

1. **Datos:** MongoDB Atlas **M0** (512 MB gratis, sin tarjeta) o Mongo local con Docker.
2. **Front:** `dist/` de Vite en **Cloudflare Pages** (gratis).
3. **API:** binario `bun build --compile` en tu laptop/VPS + **Cloudflare Tunnel** (HTTPS público sin abrir puertos ni pagar VPS).
4. **Extras gratis:** email con Resend, errores con Sentry (free), monitoreo con UptimeRobot, cron con Cloudflare/GitHub Actions.

> ⚠️ Los free tiers cambian: verifica límites y si piden tarjeta **el día que te registres**.
> Evita al empezar: Fly.io, Railway, Oracle y las nubes grandes (piden tarjeta de verificación).

---

## 🗂️ Cómo usarlo en Obsidian

Este repo *es* la sección `15-BACKEND-FRONTEND` de la bóveda. Para tenerla en tu Obsidian:

```bash
cd ~/Documents/"Obsidian Vault"
git clone https://github.com/spectrex0/tokyo-blue-devstack.git 15-BACKEND-FRONTEND
```

O ábrelo como bóveda independiente (`Open folder as vault`) si prefieres tener
la guía de desarrollo separada de tus notas de pentesting. En Obsidian los
enlaces Markdown del repo funcionan igual que los wikilinks.

---

## 🗂️ Estructura del repo

```
.
├── README.md                                      ← este archivo
├── 00 - MOC Backend Frontend.md                   ← mapa + ruta de aprendizaje
├── 01 - Bun Runtime.md
├── 02 - TypeScript Esencial.md
├── 03 - Elysia.js Backend.md
├── 04 - MongoDB y Prisma.md
├── 05 - Frontend React Vite TS.md
├── 06 - Full-Stack Elysia Eden Prisma.md
├── 07 - Trucos y Comandos.md
├── 08 - Errores Comunes y Debug.md
├── 09 - Testing.md
├── 10 - Despliegue y DevOps.md
├── 11 - Seguridad y Produccion.md
├── 12 - Expo Mobile y Reusar el Stack.md
├── 13 - Servicios Gratis sin Tarjeta.md
├── 14 - Mongo Avanzado Jobs y Observabilidad.md
├── 15 - Arquitectura y Patrones Avanzados.md
├── 16 - Auth Avanzada y Autorizacion.md
├── 17 - Rendimiento y Escalado.md
├── 18 - CICD y Entornos.md
├── 19 - Observabilidad y Operaciones.md
├── 20 - Producto Real Uploads Email y Versionado.md
├── 21 - Sistemas Distribuidos y Resiliencia.md
├── 22 - Elysia y Bun Avanzado.md
├── 23 - Frontend Avanzado.md
├── 24 - AppSec Practico para Devs.md
├── 25 - Testing Avanzado y Calidad.md
├── 26 - Proyecto Guiado Capstone.md
├── 27 - Git y Flujo Pro.md
├── 28 - Integraciones y Webhooks.md
├── 29 - Pasarelas de Pago.md
├── 30 - Verificacion por Codigo y Token.md
├── 31 - Enviadores de Correo y Plantillas.md
├── 32 - Integraciones SaaS y APIs Externas.md
├── 33 - Busqueda Mapas Storage y Analytics.md
├── 34 - IA en tu Stack.md
├── 35 - SMTP Propio y Relay a Cualquier Dominio.md
├── 36 - Bases desde Cero Bun TypeScript Elysia.md
├── 37 - Bases Mongo Prisma y Frontend.md
└── 38 - Verificacion de Base Sana.md
├── 15 - Arquitectura y Patrones Avanzados.md
├── 16 - Auth Avanzada y Autorizacion.md
├── 17 - Rendimiento y Escalado.md
├── 18 - Testing Avanzado y CICD.md
├── 19 - Observabilidad y Operaciones.md
└── 20 - Producto Real Uploads Email y Versionado.md
```

## 🧩 Decisiones del stack

| Necesidad | Por defecto en esta guía | Alternativa |
|---|---|---|
| Runtime backend | Bun (`Bun.serve` bajo Elysia) | Node (solo si un paquete nativo lo exige) |
| Framework API | Elysia + Eden Treaty | Hono (más minimal, sin Treaty) |
| ORM / datos | Prisma + MongoDB | Mongoose (modelos flexibles, hooks por documento) |
| Validación | Zod compartido front↔back | `t` de Elysia (TypeBox) solo en el back |
| Frontend web | Vite + React + TS + Tailwind v4 | Next.js si necesitas SSR/SEO |
| Auth | JWT en cookie httpOnly | Better Auth (self-hosted, $0) |

---

Hecho para construir rápido, sin pagar nada para empezar. 🔵
