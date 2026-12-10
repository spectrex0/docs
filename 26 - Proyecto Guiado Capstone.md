---
tags: [tokyo-blue/devstack, proyecto, capstone]
created: 2026-12-10
---
# 26 — Proyecto guiado: SaaS de facturas multi-tenant (capstone)

> [!abstract] Todo el stack en un proyecto real, por hitos
> Cada hito termina con un criterio verificable (un comando/curl/test).
> Sigue el orden: cada paso reutiliza notas anteriores (enlazadas).

**El producto:** API + web donde una empresa (tenant) registra usuarios,
emite facturas, sube el logo/comprobante y recibe recordatorios de pago por email.

## Hito 0 — Esqueleto del monorepo
- [ ] Estructura de [06 - Full-Stack Elysia Eden Prisma](<06 - Full-Stack Elysia Eden Prisma.md>) creada con Bun workspaces
- [ ] `docker compose up -d mongo` levanta; `bunx prisma db push` crea colecciones
- [ ] `GET /health` responde 200 (`curl localhost:3000/health`)
- Criterio: repo con `apps/api`, `apps/web`, `packages/shared` y scripts dev por app

## Hito 1 — Auth usable (registro, login, `/me`)
- [ ] Schemas Zod en `packages/shared` ([02 - TypeScript Esencial](<02 - TypeScript Esencial.md>) §5)
- [ ] Registro con hash argon2 + login con cookie httpOnly ([03 - Elysia.js Backend](<03 - Elysia.js Backend.md>), [11 - Seguridad y Produccion](<11 - Seguridad y Produccion.md>))
- [ ] Rate-limit casero en login y test de integración registro→login→/me ([09 - Testing](<09 - Testing.md>))
- Criterio: `bun test` verde incluyendo el flujo de sesión completo

## Hito 2 — Tenants, roles y anti-IDOR
- [ ] Modelos `User` (rol), `Invoice` con `tenantId` + `@@unique([tenantId, number])` ([04 - MongoDB y Prisma](<04 - MongoDB y Prisma.md>))
- [ ] Guard RBAC por rol y lecturas siempre acotadas por tenant de la sesión ([16 - Auth Avanzada y Autorizacion](<16 - Auth Avanzada y Autorizacion.md>))
- [ ] Tests: un tenant **no** puede leer la factura de otro (404, no 403) ([18 - Testing Avanzado y CICD](<18 - Testing Avanzado y CICD.md>))
- Criterio: suite con caso IDOR explícito en verde

## Hito 3 — CRUD con paginación por cursor + front real
- [ ] `GET /invoices` con cursor `(createdAt, id)` y `nextCursor` ([15 - Arquitectura y Patrones Avanzados](<15 - Arquitectura y Patrones Avanzados.md>))
- [ ] Lista web con `useInfiniteQuery` + Eden ([05 - Frontend React Vite TS](<05 - Frontend React Vite TS.md>), [23 - Frontend Avanzado](<23 - Frontend Avanzado.md>))
- [ ] Alta de factura con formulario Zod compartido y optimistic update
- Criterio: scroll infinito funciona contra tu API local sin tipos `any` en la query

## Hito 4 — Uploads y email (lo que toca producción)
- [ ] Upload de logo/comprobante a R2 (o disco en dev) con límites de tipo/tamaño ([20 - Producto Real Uploads Email y Versionado](<20 - Producto Real Uploads Email y Versionado.md>))
- [ ] Email de bienvenida y recordatorio de pago con Resend (cola simple de [14 - Mongo Avanzado Jobs y Observabilidad](<14 - Mongo Avanzado Jobs y Observabilidad.md>))
- [ ] Cron de recordatorios (setInterval o endpoint `/cron` protegido) idempotente por factura
- Criterio: subir un archivo, verlo servido, y recibir el correo de prueba en tu bandeja/sandbox

## Hito 5 — Calidad y CI
- [ ] GitHub Actions: install cacheado → `prisma db push` (mongo de CI) → `tsc --noEmit` → `bun test` → build Docker ([18 - Testing Avanzado y CICD](<18 - Testing Avanzado y CICD.md>))
- [ ] Type-contract test del cliente Eden y un chequeo Axe en `/login` ([25 - Testing Avanzado y Calidad](<25 - Testing Avanzado y Calidad.md>))
- Criterio: un push roto truena en CI *antes* de mergear, con el error claro

## Hito 6 — Salir a la calle ($0)
- [ ] Front en Cloudflare Pages + API con `bun build --compile` vía **Cloudflare Tunnel**
      (o Render free si aceptas que duerma) — receta completa en [13 - Servicios Gratis sin Tarjeta](<13 - Servicios Gratis sin Tarjeta.md>)
- [ ] CORS/cookies de producción con `secure` + dominio real (o el del túnel)
- [ ] `mongodump` programado y un restore probado en una DB vacía ([10 - Despliegue y DevOps](<10 - Despliegue y DevOps.md>))
- [ ] Smoke final: registrar usuario → crear factura → subir archivo → recibir email → verlo todo desde el front publicado

## Qué llevarte de cada hito (mentalidad)
1. **Contrato primero:** schema Zod → tipos Eden → nada de adivinar respuestas.
2. **El tenant sale de la sesión**, jamás del body (memorízalo como suena).
3. **Toda ruta privada nace con su test de 401/404** — si no hay test, no hay permiso mental de que sea segura.
4. **Gratis no es improvisado:** Saber qué se duerme, qué caduca y qué tiene respaldo *es* la arquitectura.

Si completas los 6 hitos, ya operaste el ciclo entero que cubre esta sección. Ánimo: empieza por el Hito 0 hoy mismo — `bun create elysia ./api` son 20 segundos.

Volver al índice → [00 - MOC Backend Frontend](<00 - MOC Backend Frontend.md>)
