---
tags: [tokyo-blue/devstack, verificacion, otp, 2fa]
created: 2026-12-10
---
# 30 — Verificación por código y token (OTP, magic links, TOTP 2FA)

> [!abstract] Tres sabores, una disciplina
> Códigos que expiran, tokens **hasheados** en DB y cupo de intentos.
> Nunca guardes el código/token en texto plano.

## 1) OTP por email (código de 6 dígitos)
Schema mínimo: guarda **hash** del código + expiración + intentos.
```prisma
model EmailOtp {
  id        String   @id @default(auto()) @map("_id") @db.ObjectId
  userId    String   @db.ObjectId
  codeHash  String
  expiresAt DateTime
  attempts  Int      @default(0)
  usedAt    DateTime?
  createdAt DateTime @default(now())
  @@index([userId, createdAt(sort: Desc)])
}
```
```ts
const code = String(Math.floor(100000 + Math.random() * 900000))   // mejor: crypto
const code = Array.from(crypto.getRandomValues(new Uint8Array(4)))
  .map((b) => String(b % 10)).join("").slice(0, 6).padStart(6, "0")
const codeHash = new Bun.CryptoHasher("sha256").update(`${userId}:${code}`).digest("hex")
await db.emailOtp.create({ data: { userId, codeHash, expiresAt: new Date(Date.now() + 10 * 60_000) } })
await sendMail(email, "Tu código", `Tu código de acceso es ${code}. Expira en 10 minutos.`)
```
Verificar (con límite de intentos y quemado tras uso):
```ts
const otp = await db.emailOtp.findFirst({ where: { userId, usedAt: null }, orderBy: { createdAt: "desc" } })
if (!otp || otp.expiresAt < new Date() || otp.attempts >= 5) return { status: 401, message: "codigo invalido o expirado" }
const presented = new Bun.CryptoHasher("sha256").update(`${userId}:${code}`).digest("hex")
const ok = presented === otp.codeHash
await db.emailOtp.update({ where: { id: otp.id }, data: { attempts: { increment: 1 }, ...(ok ? { usedAt: new Date() } : {}) } })
```

## 2) Magic links (token opaco en un solo link)
Mismo patrón, cambia el transporte: token aleatorio largo en el link,
hash en DB, expira en 15 min, **un solo uso**:
```ts
const token = crypto.randomUUID() + crypto.randomUUID()
const tokenHash = new Bun.CryptoHasher("sha256").update(token).digest("hex")
await db.magicLink.create({ data: { userId, tokenHash, expiresAt: new Date(Date.now() + 15 * 60_000) } })
const url = `${WEB_URL}/auth/magic?token=${token}`
await sendMail(email, "Entrar a TOKYO BLUE", `Ingresa con este link (15 min): ${url}`)
```
Al canjear: busca por hash → si expiró o ya se usó, fuera → márcalo usado → crea sesión ([16 - Auth Avanzada y Autorizacion](<16 - Auth Avanzada y Autorizacion.md>)).

## 3) TOTP 2FA (authenticator apps tipo Google/Authy)
Con `otplib` (estándar de facto):
```bash
bun add otplib
```
```ts
import { authenticator } from "otplib"

const secret = authenticator.generateSecret()                 // al enrolar
const otpauth = authenticator.keyuri(userEmail, "TOKYO BLUE", secret)
await db.totpSecret.upsert({ where: { userId }, update: { secret }, create: { userId, secret } })
// en el front: mostrar otpauth como QR (qrcode.react) para escanear

authenticator.verify({ token: userInput, secret })            // al loguear (con factor 2FA activo)
```
- Guarda el `secret` TOTP cifrado en reposo si tu modelo de amenaza lo exige
  (la base protegida suele alcanzar para proyectos personales).
- Ventana de tolerancia: `authenticator.options = { window: 1 }` para desfases de reloj leves.

## 4) Códigos de respaldo (backup codes)
Al activar 2FA, genera 8 códigos, muestra cada uno **UNA vez**, guarda solo sus hashes:
```ts
const backupCodes = Array.from({ length: 8 }, () => crypto.randomUUID().slice(0, 8))
await db.user.update({
  where: { id: userId },
  data: { backupCodeHashes: backupCodes.map((c) => new Bun.CryptoHasher("sha256").update(c).digest("hex")) },
})
return { backupCodes }   // ← solo aquí en texto claro, jamás otra vez
```
Al usar uno: lo borras del array (un solo uso) y obligas a re-login completo.

## Anti-fuerza-bruta transversal
- Intentos máximos por código/token (5) y expiración corta (≤15 min).
- Rate-limit por IP **y** por cuenta en `/verify` ([11 - Seguridad y Produccion](<11 - Seguridad y Produccion.md>)).
- Respin mínimo: pedir un OTP nuevo debe invalidar el anterior (busca el más reciente, el resto muere solo).

Siguiente → [31 - Enviadores de Correo y Plantillas](<31 - Enviadores de Correo y Plantillas.md>)
