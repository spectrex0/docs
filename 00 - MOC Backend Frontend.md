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
| 15 | [15 - Arquitectura y Patrones Avanzados](<15 - Arquitectura y Patrones Avanzados.md>) | Capas finas, paginación por cursor, soft delete, multi-tenancy |
| 16 | [16 - Auth Avanzada y Autorizacion](<16 - Auth Avanzada y Autorizacion.md>) | RBAC, refresh tokens con rotación, reset seguro, anti-IDOR y OAuth/Better Auth |
| 17 | [17 - Rendimiento y Escalado](<17 - Rendimiento y Escalado.md>) | Índices ESR, `select`, caché-aside, pools y pruebas de carga |
| 18 | [18 - Testing Avanzado y CICD](<18 - Testing Avanzado y CICD.md>) | Factories, mocks de módulos, cobertura, Playwright POM y pipeline con caché |
| 19 | [19 - Observabilidad y Operaciones](<19 - Observabilidad y Operaciones.md>) | Logs con request-id, Sentry, health/ready, métricas y apagado limpio |
| 20 | [20 - Producto Real Uploads Email y Versionado](<20 - Producto Real Uploads Email y Versionado.md>) | Uploads a disco/R2, email con Resend, versionado de API y feature flags |

## 🧩 Decisiones del stack (y cuándo desviarse)

| Necesidad | Por defecto en esta guía | Alternativa |
|---|---|---|
| Runtime backend | Bun (`Bun.serve` bajo Elysia) | Node (solo si un paquete nativo lo exige) |
| Framework API | Elysia + Eden Treaty | Hono (más minimal, sin Treaty) |
| ORM / datos | Prisma + MongoDB | Mongoose (modelos más flexibles, sin tipos de schema tan fuertes) |
| Validación | Zod compartido front↔back | `t` de Elysia (TypeBox) solo en el back |
| Frontend web | Vite + React + TS + Tailwind v4 | Next.js si necesitas SSR/SEO (tu E-NODE-WEB ya es ese caso) |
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
- Avanzado: [15 - Arquitectura y Patrones Avanzados](<15 - Arquitectura y Patrones Avanzados.md>) · [16 - Auth Avanzada y Autorizacion](<16 - Auth Avanzada y Autorizacion.md>) · [17 - Rendimiento y Escalado](<17 - Rendimiento y Escalado.md>) · [18 - Testing Avanzado y CICD](<18 - Testing Avanzado y CICD.md>) · [19 - Observabilidad y Operaciones](<19 - Observabilidad y Operaciones.md>) · [20 - Producto Real Uploads Email y Versionado](<20 - Producto Real Uploads Email y Versionado.md>)
