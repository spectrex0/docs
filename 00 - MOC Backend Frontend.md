---
tags: [tokyo-blue/devstack, moc]
created: 2026-12-10
---
# 🗺️ MOC — Backend & Frontend (Bun · TypeScript · Elysia · Mongo · Prisma)

> [!abstract] Idea central
> Un solo runtime (**Bun**), un solo lenguaje (**TypeScript** de punta a punta)
> y contratos compartidos (**Zod** + **Eden Treaty**): el front importa el tipo
> de tu API sin escribir el cliente a mano.

```mermaid
flowchart LR
    subgraph FE["Frontend (Vite + React + TS)"]
        UI["Componentes / Tailwind"]
        RQ["TanStack Query"]
    end
    subgraph BE["Backend (Elysia sobre Bun)"]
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

## 🧭 Ruta de aprendizaje (en este orden)

| # | Nota | Qué dominas al salir |
|---|------|----------------------|
| 1 | [01 - Bun Runtime](<01 - Bun Runtime.md>) | Instalar, correr, paquetes, test, build, atajos que ahorran minutos al día |
| 2 | [02 - TypeScript Esencial](<02 - TypeScript Esencial.md>) | `strict` sin dolor, genéricos útiles, `satisfies`, utilidades propias |
| 3 | [03 - Elysia.js Backend](<03 - Elysia.js Backend.md>) | API completa: rutas, plugins, auth, WS, uploads, tests sin red |
| 4 | [04 - MongoDB y Prisma](<04 - MongoDB y Prisma.md>) | Schema para Mongo (trucos y límites reales), índices, seed |
| 5 | [05 - Frontend React Vite TS](<05 - Frontend React Vite TS.md>) | Vite + Tailwind v4 + shadcn/ui + TanStack Query contra Eden |
| 6 | [06 - Full-Stack Elysia Eden Prisma](<06 - Full-Stack Elysia Eden Prisma.md>) | Monorepo `apps/api` + `apps/web` + `packages/shared`, docker y deploy |
| 7 | [07 - Trucos y Comandos](<07 - Trucos y Comandos.md>) | Cheat sheets de todo: bun, prisma, mongosh, docker, debug |
| 8 | [08 - Errores Comunes y Debug](<08 - Errores Comunes y Debug.md>) | Tabla de síntomas → causa → arreglo (los que vas a sufrir sí o sí) |
| 9 | [09 - Testing](<09 - Testing.md>) | Unitarios, integración con `app.handle`, DB de test aislada y E2E con Playwright |
| 10 | [10 - Despliegue y DevOps](<10 - Despliegue y DevOps.md>) | Docker + Caddy (HTTPS), CI con GitHub Actions, env validado y backups |
| 11 | [11 - Seguridad y Produccion](<11 - Seguridad y Produccion.md>) | Rate-limit, headers, cookies/hardening y checklist copiable |
| 12 | [12 - Expo Mobile y Reusar el Stack](<12 - Expo Mobile y Reusar el Stack.md>) | Mismo backend/schemas en React Native: Eden + SecureStore + Metro monorepo |
| 13 | [13 - Servicios Gratis sin Tarjeta](<13 - Servicios Gratis sin Tarjeta.md>) | Todo el stack a $0: Atlas M0, Pages, Tunnel, Resend… y qué servicios evitar (piden tarjeta) |
| 14 | [14 - Mongo Avanzado Jobs y Observabilidad](<14 - Mongo Avanzado Jobs y Observabilidad.md>) | Agregaciones, transacciones (con su letra pequeña), colas/cron, logs y layout tmux dev |
| 15 | [15 - Arquitectura y Patrones Avanzados](<15 - Arquitectura y Patrones Avanzados.md>) | Capas finas, paginación por cursor, soft delete y multi-tenancy |
| 16 | [16 - Auth Avanzada y Autorizacion](<16 - Auth Avanzada y Autorizacion.md>) | RBAC, refresh tokens con rotación, reset seguro y anti-IDOR |
| 17 | [17 - Rendimiento y Escalado](<17 - Rendimiento y Escalado.md>) | Índices ESR, `select`, caché-aside, pools y pruebas de carga |
| 18 | [18 - CICD y Entornos](<18 - CICD y Entornos.md>) | Pipelines con caché, filtros por ruta, GHCR, entornos y rollback |
| 19 | [19 - Observabilidad y Operaciones](<19 - Observabilidad y Operaciones.md>) | Logs con request-id, Sentry, health/ready, métricas y apagado limpio |
| 20 | [20 - Producto Real Uploads Email y Versionado](<20 - Producto Real Uploads Email y Versionado.md>) | Uploads a disco/R2, email con Resend, versionado y feature flags |
| 21 | [21 - Sistemas Distribuidos y Resiliencia](<21 - Sistemas Distribuidos y Resiliencia.md>) | Idempotencia, backoff, circuit breaker, caché y escalado |
| 22 | [22 - Elysia y Bun Avanzado](<22 - Elysia y Bun Avanzado.md>) | Plugins propios, derive/resolve, WS con salas, Bun.spawn y bun:sqlite |
| 23 | [23 - Frontend Avanzado](<23 - Frontend Avanzado.md>) | Optimistic updates, infinite cursor, Zustand vs Query, virtualización, PWA/a11y |
| 24 | [24 - AppSec Practico para Devs](<24 - AppSec Practico para Devs.md>) | Inyección NoSQL, XSS, SSRF, secretos con gitleaks y checklist OWASP |
| 25 | [25 - Testing Avanzado y Calidad](<25 - Testing Avanzado y Calidad.md>) | Type-tests, fast-check, k6, regresión visual y axe |
| 26 | [26 - Proyecto Guiado Capstone](<26 - Proyecto Guiado Capstone.md>) | SaaS de facturas multi-tenant en 6 hitos verificables |
| 27 | [27 - Git y Flujo Pro](<27 - Git y Flujo Pro.md>) | Worktrees, rebase, bisect, conventional commits y plantilla de PR |
| 28 | [28 - Integraciones y Webhooks](<28 - Integraciones y Webhooks.md>) | HMAC saliente, receptor idempotente, API keys hasheadas y rotación |
| 29 | [29 - Pasarelas de Pago](<29 - Pasarelas de Pago.md>) | Stripe Checkout + webhook HMAC, PaymentIntents, MercadoPago/PayPal de un vistazo |
| 30 | [30 - Verificacion por Codigo y Token](<30 - Verificacion por Codigo y Token.md>) | OTP por email, magic links, TOTP 2FA y códigos de respaldo hasheados |
| 31 | [31 - Enviadores de Correo y Plantillas](<31 - Enviadores de Correo y Plantillas.md>) | Resend/Brevo/SendGrid/SES/Gmail SMTP, plantillas, adjuntos y DNS SPF/DKIM/DMARC |
| 32 | [32 - Integraciones SaaS y APIs Externas](<32 - Integraciones SaaS y APIs Externas.md>) | Cliente HTTP resiliente, OAuth client-credentials, SMS/WhatsApp y n8n |
| 33 | [33 - Busqueda Mapas Storage y Analytics](<33 - Busqueda Mapas Storage y Analytics.md>) | Meilisearch, Nominatim/Leaflet, storage S3/MinIO y analytics self-hosted |
| 34 | [34 - IA en tu Stack](<34 - IA en tu Stack.md>) | OpenAI/Anthropic/Groq por fetch, streaming SSE, Ollama local $0 y guardarraíles |
| 35 | [35 - SMTP Propio y Relay a Cualquier Dominio](<35 - SMTP Propio y Relay a Cualquier Dominio.md>) | Mailpit dev, docker-mailserver, Postfix+DKIM, PTR/puerto 25 y relay listo para Gmail/Outlook |
| 36 | [36 - Bases desde Cero Bun TypeScript Elysia](<36 - Bases desde Cero Bun TypeScript Elysia.md>) | Instalar Bun, tsconfig desde cero a mano y primera API Elysia con smoke test |
| 37 | [37 - Bases Mongo Prisma y Frontend](<37 - Bases Mongo Prisma y Frontend.md>) | Docker/Mongo, Prisma a mano (schema+seed) y Vite+Tailwind desde cero |
| 38 | [38 - Verificacion de Base Sana](<38 - Verificacion de Base Sana.md>) | Rutina de 2 min para probar TODO el stack y fallos típicos de primer arranque |
| 15 | [15 - Arquitectura y Patrones Avanzados](<15 - Arquitectura y Patrones Avanzados.md>) | Capas finas, paginación por cursor, soft delete, multi-tenancy |
| 16 | [16 - Auth Avanzada y Autorizacion](<16 - Auth Avanzada y Autorizacion.md>) | RBAC, refresh tokens con rotación, reset seguro, anti-IDOR y OAuth/Better Auth |
| 17 | [17 - Rendimiento y Escalado](<17 - Rendimiento y Escalado.md>) | Índices ESR, `select`, caché-aside, pools y pruebas de carga |
| 19 | [19 - Observabilidad y Operaciones](<19 - Observabilidad y Operaciones.md>) | Logs con request-id, Sentry, health/ready, métricas y apagado limpio |
| 20 | [20 - Producto Real Uploads Email y Versionado](<20 - Producto Real Uploads Email y Versionado.md>) | Uploads a disco/R2, email con Resend, versionado de API y feature flags |

## 🧩 Decisiones del stack (y cuándo desviarse)

| Necesidad | Por defecto en esta guía | Alternativa |
|---|---|---|
| Runtime backend | Bun (`Bun.serve` bajo Elysia) | Deno Deploy (solo despliegues edge) |
| Framework API | Elysia + Eden Treaty | Hono (más minimal, sin Treaty) |
| ORM / datos | Prisma + MongoDB | Mongoose (modelos más flexibles, sin tipos de schema tan fuertes) |
| Validación | Zod compartido front↔back | `t` de Elysia (TypeBox) solo en el back |
| Frontend web | Vite + React + TS + Tailwind v4 | Next.js si necesitas SSR/SEO (tu ECF-NODE-WEB ya es ese caso) |
| Auth | JWT en cookie httpOnly (`@elysiajs/jwt`) | Better Auth si quieres OAuth/magic links listos |

> [!tip] Regla de oro del stack
> Si el back y el front están en el mismo repo monorepo, **nunca** escribas tipos de respuesta a mano: exporta `type App = typeof app` y deja que Eden los genere.

## ⚡ Comandos de arranque (resumen)
```bash
bun create elysia ./api            # backend nuevo
bun create vite@latest web -- --template react-ts   # frontend (luego: bun add en web/)
bun add -d typescript @types/bun prisma   # tipos + ORM tooling
bunx prisma init --datasource-provider mongodb     # schema Mongo listo
bun --hot src/index.ts             # dev con hot-reload (Elysia)
bun test                           # tests
```

## 🔗 Enlaces internos
- Desarrollo: [01 - Bun Runtime](<01 - Bun Runtime.md>) · [02 - TypeScript Esencial](<02 - TypeScript Esencial.md>) · [07 - Trucos y Comandos](<07 - Trucos y Comandos.md>)
- Backend: [03 - Elysia.js Backend](<03 - Elysia.js Backend.md>) · [04 - MongoDB y Prisma](<04 - MongoDB y Prisma.md>)
- Frontend: [05 - Frontend React Vite TS](<05 - Frontend React Vite TS.md>)
- Todo junto: [06 - Full-Stack Elysia Eden Prisma](<06 - Full-Stack Elysia Eden Prisma.md>) · [08 - Errores Comunes y Debug](<08 - Errores Comunes y Debug.md>)
- Producción y extras: [09 - Testing](<09 - Testing.md>) · [10 - Despliegue y DevOps](<10 - Despliegue y DevOps.md>) · [11 - Seguridad y Produccion](<11 - Seguridad y Produccion.md>) · [12 - Expo Mobile y Reusar el Stack](<12 - Expo Mobile y Reusar el Stack.md>) · [13 - Servicios Gratis sin Tarjeta](<13 - Servicios Gratis sin Tarjeta.md>) · [14 - Mongo Avanzado Jobs y Observabilidad](<14 - Mongo Avanzado Jobs y Observabilidad.md>)
- Avanzado: [15 - Arquitectura y Patrones Avanzados](<15 - Arquitectura y Patrones Avanzados.md>) · [16 - Auth Avanzada y Autorizacion](<16 - Auth Avanzada y Autorizacion.md>) · [17 - Rendimiento y Escalado](<17 - Rendimiento y Escalado.md>) · [18 - CICD y Entornos](<18 - CICD y Entornos.md>) · [19 - Observabilidad y Operaciones](<19 - Observabilidad y Operaciones.md>) · [20 - Producto Real Uploads Email y Versionado](<20 - Producto Real Uploads Email y Versionado.md>)
- Integraciones y servicios: [21 - Sistemas Distribuidos y Resiliencia](<21 - Sistemas Distribuidos y Resiliencia.md>) · [22 - Elysia y Bun Avanzado](<22 - Elysia y Bun Avanzado.md>) · [23 - Frontend Avanzado](<23 - Frontend Avanzado.md>) · [24 - AppSec Practico para Devs](<24 - AppSec Practico para Devs.md>) · [25 - Testing Avanzado y Calidad](<25 - Testing Avanzado y Calidad.md>) · [26 - Proyecto Guiado Capstone](<26 - Proyecto Guiado Capstone.md>) · [27 - Git y Flujo Pro](<27 - Git y Flujo Pro.md>) · [28 - Integraciones y Webhooks](<28 - Integraciones y Webhooks.md>) · [29 - Pasarelas de Pago](<29 - Pasarelas de Pago.md>) · [30 - Verificacion por Codigo y Token](<30 - Verificacion por Codigo y Token.md>) · [31 - Enviadores de Correo y Plantillas](<31 - Enviadores de Correo y Plantillas.md>) · [32 - Integraciones SaaS y APIs Externas](<32 - Integraciones SaaS y APIs Externas.md>) · [33 - Busqueda Mapas Storage y Analytics](<33 - Busqueda Mapas Storage y Analytics.md>) · [34 - IA en tu Stack](<34 - IA en tu Stack.md>) · [35 - SMTP Propio y Relay a Cualquier Dominio](<35 - SMTP Propio y Relay a Cualquier Dominio.md>)
- Bases desde cero: [36 - Bases desde Cero Bun TypeScript Elysia](<36 - Bases desde Cero Bun TypeScript Elysia.md>) · [37 - Bases Mongo Prisma y Frontend](<37 - Bases Mongo Prisma y Frontend.md>) · [38 - Verificacion de Base Sana](<38 - Verificacion de Base Sana.md>)
- Facturación electrónica RD (DGII): [39 - Ser Emisor Electronico DGII Paso a Paso](<39 - Ser Emisor Electronico DGII Paso a Paso.md>)
