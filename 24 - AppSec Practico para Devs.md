---
tags: [tokyo-blue/devstack, seguridad, appsec]
created: 2026-12-10
---
# 24 — AppSec práctico para devs (con código)

> [!abstract] El otro lado del pentest
> Ahora eres el defensor: cómo evitar en tu propio stack los bugs que
> buscas en los CTFs de tu bóveda (inyección NoSQL, XSS, SSRF, secretos).

## 1) Inyección NoSQL: tu Mongo + JSON es el vector
**El ataque:** el cliente manda un objeto donde esperas un string:
```json
{ "email": { "$gt": "" }, "password": { "$gt": "" } }
```
Si eso llega crudo a `findOne({ email: body.email })`, Mongo interpreta operadores y puede autenticar sin saber la clave.
**La defensa (3 capas, úsalas todas):**
```ts
// 1) Schema estricto: email TIENE que ser string (Zod)
const LoginSchema = z.object({ email: z.string().email(), password: z.string().min(8) }).strict()

// 2) Nunca pases body crudo a una query: usa los campos ya validados
await db.user.findUnique({ where: { email: body.email } })   // body.email: string garantizado

// 3) Rechaza claves $ en objetos de usuario (cinturón extra)
function assertNoOperators(v: unknown): void {
  if (v && typeof v === "object") {
    for (const [k, val] of Object.entries(v as Record<string, unknown>)) {
      if (k.startsWith("$")) throw new Error(`operador prohibido: ${k}`)
      assertNoOperators(val)
    }
  }
}
```

## 2) XSS: React te protege hasta que lo anulas
- React escapa por defecto. El peligro es `dangerouslySetInnerHTML` con HTML de usuario.
- Si de verdad necesitas renderizar HTML ajeno: sanitiza con DOMPurify antes.
```bash
bun add dompurify
```
```tsx
import DOMPurify from "dompurify"
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(userHtml) }} />
```
- Y pon CSP (cabecera) como segunda muralla: `default-src 'self'` limita scripts externos aunque algo se cuele.

## 3) SSRF: cuando tu API fetchea URLs del usuario
```ts
const PRIVATE_RANGES = [/^10\./, /^127\./, /^192\.168\./, /^172\.(1[6-9]|2\d|3[01])\./, /^169\.254\./, /^::1$/, /^fe80:/]
```
Versión correcta y simple: valida contra **allowlist de hosts** si puedes; si no, resuelve el DNS, verifica que *todas* las IPs resueltas sean públicas (nada de rangos privados/loopback/link-local) y recién entonces fetchea.
> [!warning] TOCTOU
> Entre resolver y conectar, un atacante con DNS puede rebindar el nombre a una IP interna. La defensa completa requiere pinnear la IP tras validar — anótalo como riesgo residual si tu caso lo permite.

## 4) Secretos fuera del repo (CI con gitleaks)
```yaml
# .github/workflows/secret-scan.yml
name: Secret scan
on: [push, pull_request]
jobs:
  gitleaks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: gitleaks/gitleaks-action@v2
        env: { GITHUB_TOKEN: "${{ secrets.GITHUB_TOKEN }}" }
```
Y en local, la costumbre de oro: `.env` en `.gitignore` desde el primer commit.

## 5) Checklist AppSec del stack (mapea cada ítem a una nota)
- [ ] Inputs validados con Zod estricto en **todo** endpoint ([03 - Elysia.js Backend](<03 - Elysia.js Backend.md>))
- [ ] Sin operadores `$` crudos a Mongo; queries siempre con campos validados (arriba)
- [ ] Passwords con argon2 (`Bun.password`), sesiones httpOnly ([11 - Seguridad y Produccion](<11 - Seguridad y Produccion.md>))
- [ ] Autorización en el back por recurso/tenant, anti-IDOR 404 ([16 - Auth Avanzada y Autorizacion](<16 - Auth Avanzada y Autorizacion.md>))
- [ ] Headers: CSP, `X-Content-Type-Options`, `X-Frame-Options`, HSTS en HTTPS
- [ ] Rate-limit en auth + uploads con límites de tipo/tamaño
- [ ] `bun audit` en CI ([18 - Testing Avanzado y CICD](<18 - Testing Avanzado y CICD.md>))
- [ ] Errores del servidor sin stack traces al cliente ([19 - Observabilidad y Operaciones](<19 - Observabilidad y Operaciones.md>))

Revísalo contra el OWASP Top 10 cada vez que agregues una superficie nueva (ruta, upload, webhook, fetch a URL de usuario…).

Siguiente → [25 - Testing Avanzado y Calidad](<25 - Testing Avanzado y Calidad.md>)
