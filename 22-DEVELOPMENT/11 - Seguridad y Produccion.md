---
tags: [tokyo-blue/devstack, seguridad, produccion]
created: 2026-12-10
---
# 11 — Seguridad y Producción (checklist aplicada al stack)

> [!abstract] Alcance
> Lo esencial que convierte este stack de “demo” a “defendible”: contraseñas,
> sesiones, rate-limit, headers, CORS, secretos y auditoría de dependencias.

## Contraseñas (hashing correcto)
```ts
// Bun.password = argon2id moderno, sin dependencia extra
const hash = await Bun.password.hash(body.password)
await Bun.password.verify(body.password, user.passwordHash)
```
- Nunca texto plano, nunca MD5/SHA a pelo. Argon2id (Bun) o bcrypt son el estándar.
- Al verificar login, si el usuario no existe, verifica contra un hash dummy
  para que el timing no revele qué cuentas existen.

## Rate-limit casero en login (cero dependencias, cero APIs que adivinar)
```ts
// apps/api/src/lib/rateLimit.ts
const hits = new Map<string, number[]>()
export function rateLimited(key: string, max = 5, windowMs = 60_000) {
  const now = Date.now()
  const arr = (hits.get(key) ?? []).filter((t) => now - t < windowMs)
  arr.push(now)
  hits.set(key, arr)
  return arr.length > max
}
// úsalo en el handler:
.post("/auth/login", async ({ body, request, set }) => {
  const ip = request.headers.get("x-forwarded-for") ?? "local"
  if (rateLimited(`login:${ip}`)) { set.status = 429; return { message: "demasiados intentos" } }
  // ...sigue tu lógica de login
})
```
> [!note] En producción multi-instancia
> Este limiter vive en memoria del proceso. Si algún día corres varias réplicas,
> muévelo a Redis/Upstash ([13 - Servicios Gratis sin Tarjeta](<13 - Servicios Gratis sin Tarjeta.md>)) o usa
> `@elysiajs/rate-limit` revisando su README para la versión instalada.

## Headers de seguridad (en `onAfterResponse`)
```ts
.onAfterResponse(({ set, request }) => {
  set.headers = {
    ...set.headers,
    "X-Content-Type-Options": "nosniff",
    "X-Frame-Options": "DENY",
    "Referrer-Policy": "strict-origin-when-cross-origin",
    ...(request.headers.get("x-forwarded-proto") === "https"
      ? { "Strict-Transport-Security": "max-age=31536000; includeSubDomains" }
      : {}),
  }
})
```

## Sesiones y cookies (patrón del stack)
```ts
cookie.auth.set({
  value: token,
  httpOnly: true,          // JS no la lee: inmune a XSS básico
  sameSite: "lax",         // CSRF básico mitigado (strict = más duro, rompe flujos externos)
  secure: process.env.NODE_ENV === "production", // solo HTTPS en prod
  path: "/",
  maxAge: 7 * 86400,
})
```
- El JWT va **firmado** (`JWT_SECRET` ≥32 chars) y con `exp` corto-medio (7 días aquí).
- En apps móviles el patrón cambia: token en SecureStore, no cookie ([12 - Expo Mobile y Reusar el Stack](<12 - Expo Mobile y Reusar el Stack.md>)).

## CORS bien puesto
```ts
cors({ origin: ["https://tu-dominio.com"], credentials: true })
```
- Con `credentials: true`, **nunca** `origin: "*"` (los navegadores lo rechazan y es mala práctica).
- Lista blanca explícita por entorno (localhost en dev, dominio real en prod).

## Secretos e higiene
- `.env` en `.gitignore`; commitea solo `.env.example` con valores falsos.
- Rota `JWT_SECRET` si sospechas filtración: invalida todas las sesiones (ese es el punto de rotarlo).
- Antes de subir código: `git log -p | grep -iE "password|secret|token|sk-"` como humo rápido;
  para proyectos serios usa `gitleaks` en CI.
- Roles mínimos por ruta: lo privado tras guard de sesión ([03 - Elysia.js Backend](<03 - Elysia.js Backend.md>));
  lo de admin, con chequeo de rol **en el back siempre** (nunca solo en el front).

## Dependencias
```bash
bun audit                 # vulnerabilidades conocidas en el lockfile
bun update                # sube dentro de los rangos ^ de package.json
bun outdated              # qué paquetes tienen versión nueva mayor
```
- Fija versiones en producción (`--frozen-lockfile` en CI/Docker).
- Desinstala lo que no uses: cada dependencia es superficie.

## Checklist de hardening (copiable)
- [ ] Passwords con `Bun.password.hash`; login con respuesta genérica (no revelar si existe el usuario)
- [ ] Rate-limit en endpoints de auth (login/registro/reset)
- [ ] Headers de seguridad en toda respuesta (snippet de arriba)
- [ ] CORS con orígenes exactos + `credentials` solo si usas cookies
- [ ] Cookies `httpOnly` + `sameSite` (+ `secure` en HTTPS)
- [ ] Validación Zod en **todos** los inputs (body/params/query) — el front no es frontera de confianza
- [ ] Errores del back sin stack traces ni mensajes internos en producción
- [ ] `bun audit` en CI y lockfile commiteado
- [ ] Mongo con auth fuerte, sin puerto público abierto a internet a pelo
- [ ] Backups probados ([10 - Despliegue y DevOps](<10 - Despliegue y DevOps.md>) → mongodump/restore)

Siguiente → [13 - Servicios Gratis sin Tarjeta](<13 - Servicios Gratis sin Tarjeta.md>)
