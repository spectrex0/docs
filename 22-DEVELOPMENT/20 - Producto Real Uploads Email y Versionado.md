---
tags: [tokyo-blue/devstack, producto, uploads]
created: 2026-12-10
---
# 20 — Producto real: uploads, email, versionado y feature flags

> [!abstract] Lo que separa una demo de un producto
> Subir archivos a Object Storage, mandar correos transaccionales,
> versionar la API sin romper clientes y encender/apagar funciones por
> configuración del servidor.

## Uploads: local en dev, S3/R2 en producción
**Dev (cero infra):** guarda en disco con `Bun.write` y sírvelo estático.
```ts
.post("/upload", async ({ body }) => {
  const key = `avatars/${crypto.randomUUID()}-${body.file.name}`
  await Bun.write(`uploads/${key}`, body.file)
  return { url: `/files/${key}` }
}, { body: t.Object({ file: t.File() }) })
```
**Prod (Cloudflare R2, compatible S3, sin egress fees):**
```bash
bun add @aws-sdk/client-s3 @aws-sdk/s3-request-presigner
```
```ts
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3"
import { getSignedUrl } from "@aws-sdk/s3-request-presigner"

const s3 = new S3Client({
  region: "auto",                                   // R2 usa "auto"
  endpoint: process.env.R2_ENDPOINT,                // https://<account_id>.r2.cloudflarestorage.com
  credentials: { accessKeyId: process.env.R2_ACCESS_KEY!, secretAccessKey: process.env.R2_SECRET! },
})
export const BUCKET = process.env.R2_BUCKET!

// Opción A (archivo chico, pasa por tu API):
await s3.send(new PutObjectCommand({
  Bucket: BUCKET, Key: key, Body: await body.file.arrayBuffer(), ContentType: body.file.type,
}))
return { url: key }

// Opción B (archivo grande): URL firmada para subir directo del navegador a R2
const url = await getSignedUrl(s3, new PutObjectCommand({ Bucket: BUCKET, Key: key }), { expiresIn: 600 })
```
> [!tip] Cuándo firmar
> Archivo < ~10 MB y poca frecuencia → Opción A (tu API valida tipo/tamaño).
> Grande o frecuente → Opción B: el binario nunca toca tu servidor.

## Email transaccional con Resend (fetch directo, sin SDK)
```ts
export async function sendMail(to: string, subject: string, text: string) {
  const res = await fetch("https://api.resend.com/emails", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.RESEND_API_KEY}`,
      "content-type": "application/json",
    },
    body: JSON.stringify({ from: "TOKYO BLUE <no-reply@tudominio.com>", to, subject, text }),
  })
  if (!res.ok) throw new Error(`resend ${res.status}: ${await res.text()}`)
}
```
- En dev, prueba con la sandbox de Mailtrap/Ethereal: así nunca envías correos reales con datos de juguete.
- Encola los envíos si no son urgentes ([14 - Mongo Avanzado Jobs y Observabilidad](<14 - Mongo Avanzado Jobs y Observabilidad.md>)).
- Plantillas como funciones que devuelven `{ subject, text, html }` — sin motor de templates hasta que duela.

## Versionado de API (sin romper el front)
```
api (v1) ──► /v1/auth/login     ← el front actual consume ESTE tipo App
api (v2) ──► /v2/...            ← cuando rompas contrato, nace aquí al lado
```
```ts
// apps/api/src/index.ts
export const app = new Elysia().use(v1Routes).use(v2Routes)
{ prefix: "/v1" } // en el módulo de rutas v1
```
- Nunca mutas el contrato de `/v1` a escondidas: campos nuevos = aditivos (ok), borrar/renombrar = v2.
- Al deprecar: responde `Deprecation: true` y fecha en el header, y avisa en el front con una migración medida.

## Feature flags sin SaaS (tabla en tu Mongo)
```prisma
model FeatureFlag {
  id            String @id @default(auto()) @map("_id") @db.ObjectId
  key           String @unique
  enabled       Boolean @default(false)
  rolloutPercent Int @default(0)     // 0-100: % de usuarios que lo ven
}
```
```ts
function bucketFor(key: string, userId: string) {
  const hex = new Bun.CryptoHasher("sha256").update(`${key}:${userId}`).digest("hex")
  return Number(BigInt("0x" + hex.slice(0, 8)) % 100n)
}
export async function isEnabled(key: string, userId?: string) {
  const flag = await db.featureFlag.findUnique({ where: { key } })
  if (!flag?.enabled || !userId) return false
  return bucketFor(key, userId) < flag.rolloutPercent   // rollout determinista por usuario
}
```
Para empezar, flags en `.env` alcanzan; esta tabla es para cuando necesites encender/apagar sin redeploy.

## Checklist de “producto real”
- [ ] Uploads validados (tipo, tamaño máximo) y fuera del disco del servidor en prod
- [ ] Email transaccional funcionando (confirmación + reset) sin secretos en el repo
- [ ] API versionada construida para poder romper contrato sin morir
- [ ] Flags para lo riesgoso (pagos, rediseños) detrás de un switch del servidor
- [ ] Seed de demo y datos de prueba *fuera* de los datos de clientes reales

Volver al índice → [00 - MOC Backend Frontend](<00 - MOC Backend Frontend.md>)
