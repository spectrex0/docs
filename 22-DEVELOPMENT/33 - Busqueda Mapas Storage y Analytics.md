---
tags: [tokyo-blue/devstack, busqueda, mapas, storage]
created: 2026-12-10
---
# 33 — Búsqueda, mapas, storage y analytics (servicios extra)

> [!abstract] Las piezas que le dan superpoderes a un CRUD
> Buscador dedicado (Meilisearch), geocoding con OpenStreetMap, mapas con
> Leaflet, almacenamiento S3-compatible y analytics sin cookies invasivas.

## Búsqueda full-text con Meilisearch (Docker en 1 minuto)
```yaml
  meili:
    image: getmeili/meilisearch:v1
    ports: ["7700:7700"]
    environment: { MEILI_MASTER_KEY: "${MEILI_MASTER_KEY:?ponlo-en-tu-.env}" }
    volumes: ["meili-data:/meili_data"]
```
```ts
const MEILI = process.env.MEILI_URL ?? "http://localhost:7700"
const headers = { Authorization: `Bearer ${process.env.MEILI_MASTER_KEY}`, "content-type": "application/json" }

// indexar (al crear/actualizar un documento en Mongo):
await fetch(`${MEILI}/indexes/posts/documents`, {
  method: "POST", headers,
  body: JSON.stringify([{ id: post.id, title: post.title, body: post.body }]),
})
// 👆 Meilisearch acepta ids string: si tu id tiene caracteres raros, usa un slug/uuid como id de índice

// buscar:
const res = await fetch(`${MEILI}/indexes/posts/search`, {
  method: "POST", headers, body: JSON.stringify({ q: "factura servidor", limit: 20 }),
})
const { hits } = await res.json()
```
- **Sincronía simple:** doble escritura (Mongo + índice) en el servicio de escritura.
  Si una falla, un job diario reindexa desde Mongo (red de seguridad).
- Alternativa cerrada y simple: **Typesense** (misma idea, TS-strict, un binario) — elige uno, no los dos.
- ¿Cuándo *no*? Con <10k documentos y filtros simples, el índice de Mongo + `$text` alcanza.

## Geocoding con OpenStreetMap (Nominatim, gratis con reglas)
```ts
export async function geocode(query: string) {
  const url = `https://nominatim.openstreetmap.org/search?format=json&limit=1&q=${encodeURIComponent(query)}`
  const res = await fetch(url, {
    headers: { "User-Agent": "tokyo-blue-app/1.0 (contacto@tudominio.com)" },  // obligatorio por política de uso
  })
  const [first] = (await res.json()) as Array<{ lat: string; lon: string; display_name: string }>
  return first ? { lat: Number(first.lat), lng: Number(first.lon), label: first.display_name } : null
}
```
> [!warning] Política de Nominatim
> Máx ~1 req/s, cachea resultados en tu DB y no la uses para tracking masivo.
> Para volumen serio, auto-alójala (Docker `nominatim` con datos regionales) o usa un proveedor pago.

## Mapas en el front con Leaflet (sin API key)
```bash
bun add leaflet
bun add -d @types/leaflet
```
```tsx
import { useEffect, useRef } from "react"
import L from "leaflet"
import "leaflet/dist/leaflet.css"

export function MiniMap({ lat, lng }: { lat: number; lng: number }) {
  const ref = useRef<HTMLDivElement>(null)
  useEffect(() => {
    if (!ref.current) return
    const map = L.map(ref.current).setView([lat, lng], 13)
    L.tileLayer("https://tile.openstreetmap.org/{z}/{x}/{y}.png", {
      attribution: "&copy; OpenStreetMap contributors",
    }).addTo(map)
    L.marker([lat, lng]).addTo(map)
    return () => { map.remove() }
  }, [lat, lng])
  return <div ref={ref} className="h-64 w-full rounded-xl" />
}
```
Tiles de OpenStreetMap = gratis para uso ligero; para producción pesada, proveedor de tiles con SLA.

## Storage: elige tu S3 (detalle en [20 - Producto Real Uploads Email y Versionado](<20 - Producto Real Uploads Email y Versionado.md>))
| Opción | Costo | Cuándo |
|---|---|---|
| Disco local (`Bun.write`) | $0 | Dev y proyectos de una sola máquina |
| Cloudflare R2 | Free tier, **sin egress fees** | Prod barata, archivos públicos |
| MinIO self-hosted (Docker) | $0 (tu disco) | Lab/privado, tu propio “S3” en casa |
| Supabase Storage | Free tier | Si ya estás en Supabase ([13 - Servicios Gratis sin Tarjeta](<13 - Servicios Gratis sin Tarjeta.md>)) |

```yaml
  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    ports: ["9000:9000", "9001:9001"]
    environment: { MINIO_ROOT_USER: tokyo, MINIO_ROOT_PASSWORD: tokyo12345 }
    volumes: ["minio-data:/data"]
```
El código S3 de la nota 20 sirve tal cual contra MinIO cambiando `endpoint` a `http://localhost:9000`.

## Analytics sin humo
- **Umami** (self-host, ligero): script en el front + su propia DB (Postgres/MySQL).
- **Plausible** (self-host con Postgres): panel simple, sin cookies → sin banner de consentimiento en muchos casos.
- **PostHog** (self-host o cloud free): suite completa (analytics + errores + feature flags); más pesado de operar.
Patrón de inserción (Umami):
```html
<script defer src="https://tu-umami.com/script.js" data-website-id="TU-ID"></script>
```

Siguiente → [34 - IA en tu Stack](<34 - IA en tu Stack.md>)
