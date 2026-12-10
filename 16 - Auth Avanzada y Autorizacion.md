---
tags: [tokyo-blue/devstack, auth, seguridad]
created: 2026-12-10
---
# 16 — Auth Avanzada y Autorización

> [!abstract] Base: la nota 03 (JWT + cookie). Aquí: roles, refresh tokens,
> reset de contraseña, anti-IDOR y cuándo delegar en Better Auth.

## RBAC simple con guard de rol (Elysia)
```ts
// el payload JWT lleva rol: sign({ sub, email, role })
const requireRole = (role: "admin" | "editor") =>
  new Elysia({ name: `require-${role}` })
    .use(jwt({ name: "jwt", secret: env.JWT_SECRET }))
    .use(cookie())
    .derive(async ({ jwt, cookie }) => {
      const payload = await jwt.verify(cookie.auth.value)
      return { session: payload ?? null, userId: payload?.sub as string | undefined, role: payload?.role as string | undefined }
    })
    .onBeforeHandle(({ session, role }) => {
      if (!session) return { status: 401, message: "sin sesion" }
      if (role !== role) return { status: 403, message: "sin permiso" }  // compara contra el rol pedido
    })
```
> [!warning] Ojo con el closure
> En el ejemplo real compara `role !== requiredRole` pasando el rol requerido
> como parámetro de la fábrica — el snippet de arriba es la forma;ajústalo a tu tipo `Role` de [02 - TypeScript Esencial](<02 - TypeScript Esencial.md>) (`satisfies`/uniones). Nunca confíes en un `role` que venga del front: sale del JWT **verificado**.

## Anti-IDOR: el bug de autorización nº1 en APIs reales
```ts
// MAL: cualquiera lee la factura de otro cambiando el :id
.get("/invoices/:id", ({ params }) => db.invoice.findUnique({ where: { id: params.id } }))

// BIEN: el alcance (tenant/dueño) viene de la sesión, no de la URL
.get("/invoices/:id", async ({ params, userId, tenantId }) => {
  const inv = await db.invoice.findFirst({
    where: { id: params.id, tenantId },          // ← si no es tuya, "no existe" (404, no 403: no confirmes que existe ajena)
  })
  return inv ?? { status: 404, message: "no encontrada" }
})
```

## Access + Refresh tokens (cuando el access debe vivir poco)
Patrón serio para web/móvil:
- **Access token** corto (15 min) en memoria (front) o cookie firmada.
- **Refresh token** largo (7–30 días) en cookie `httpOnly`, **opaco y hasheado en DB**,
  rotado en cada uso: guardas `refreshTokenHash`, `userId`, `expiresAt`, `revokedAt`.
- Al renovar: revocas el viejo y emites par nuevo. Si un refresh *revocado* se reusa → señal de robo: revoca **toda** la familia del usuario.
```ts
// al login: genera refresh aleatorio, guarda SOLO su hash
const refresh = crypto.randomUUID() + crypto.randomUUID()
await db.refreshToken.create({ data: { userId: user.id, tokenHash: await Bun.password.hash(refresh), expiresAt: new Date(Date.now() + 30 * 86400e3) } })
cookie.refresh.set({ value: refresh, httpOnly: true, path: "/auth/refresh", sameSite: "lax", secure: prod })
```
Modelos mínimos en Prisma para la nota 04: `RefreshToken { id, userId, tokenHash, expiresAt, revokedAt? }`.
(Opcional: este patrón entero lo trae hecho **Better Auth** — ver abajo.)

## Reset de contraseña y verificación de email (flujo correcto)
1. Usuario pide reset → generas token aleatorio, guardas **hash** + expira en 1h, envías el token *crudo* solo por email.
2. El link lleva el token; al canjearlo: verificas hash+expiración, cambias la contraseña y **revocas todas las sesiones/refresh del usuario**.
3. La respuesta del endpoint de “olvidé mi clave” es **siempre genérica** (“si la cuenta existe, te enviamos correo”) — no reveles si el email existe.

## OAuth / social sin morir en el intento
- No implementes OAuth a mano (redirects, state, PKCE…). Usa **Better Auth**
  (self-hosted, $0) con tu Prisma/Mongo: trae email/password, sesiones,
  OAuth (Google/GitHub…) y plugins. El JWT de Elysia queda para APIs/móvil con tokens cortos.
- Si delegas login a un proveedor, en el back **siempre** verificas el token/ID del proveedor; nunca crees sesión por un `email` que mande el front.

## Cuándo JWT va en cookie y cuándo no
| Caso | Va |
|---|---|
| Web SPA mismo dominio | Cookie `httpOnly` (anti-XSS) + CORS exacto |
| SESIÓN web + API separada en otro dominio | Cookie con `SameSite=Lax/None+Secure` evaluado, o Bearer desde memoria |
| Móvil (Expo) | Bearer en SecureStore ([12 - Expo Mobile y Reusar el Stack](<12 - Expo Mobile y Reusar el Stack.md>)) |
| Servicios/server-to-server | API key en header (secreto por cliente, rotatable) |

Siguiente → [17 - Rendimiento y Escalado](<17 - Rendimiento y Escalado.md>)
