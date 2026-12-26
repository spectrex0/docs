---
tags: [tokyo-blue/devstack, frontend, react]
created: 2026-12-10
---
# 23 — Frontend avanzado (React/Vite)

> [!abstract] Después del CRUD bonito
> Optimistic updates, infinite scroll con cursor, estado cliente vs servidor,
> listas virtuales, PWA mínima y accesibilidad práctica. Base: [05 - Frontend React Vite TS](<05 - Frontend React Vite TS.md>).

## TanStack Query avanzado (donde se gana el 80% del feeling)
```tsx
// Infinite scroll con cursor (el mismo nextCursor de [[15 - Arquitectura y Patrones Avanzados]])
const query = useInfiniteQuery({
  queryKey: ["posts"],
  initialPageParam: undefined as string | undefined,
  queryFn: async ({ pageParam }) => {
    const { data, error } = await api.posts.get({ query: { cursor: pageParam, limit: 20 } })
    if (error) throw new Error(error.value.message)
    return data                      // { items, nextCursor }
  },
  getNextPageParam: (last) => last.nextCursor ?? undefined,
})
// uso: query.data.pages.flatMap(p => p.items) · query.fetchNextPage() al llegar al fondo
```
```tsx
// Optimistic update: pinta el cambio ANTES de que responda el server
import { useMutation, useQueryClient, type InfiniteData } from "@tanstack/react-query"

interface Post { id: string; title: string }
interface PostsPage { items: Post[]; nextCursor: string | null }

const qc = useQueryClient()
const mut = useMutation({
  mutationFn: async (title: string) => {
    const { data, error } = await api.posts.post({ title })
    if (error) throw new Error(error.value.message)
    return data
  },
  onMutate: async (title: string) => {
    await qc.cancelQueries({ queryKey: ["posts"] })
    const prev = qc.getQueryData<InfiniteData<PostsPage>>(["posts"])
    const temp: Post = { id: `temp-${Date.now()}`, title }
    qc.setQueryData<InfiniteData<PostsPage>>(["posts"], (old) => {
      if (!old) return old
      return {
        ...old,
        pages: old.pages.map((page, i) => (i === 0 ? { ...page, items: [temp, ...page.items] } : page)),
      }
    })
    return { prev }
  },
  onError: (_error, _vars, ctx) => {
    if (ctx?.prev) qc.setQueryData(["posts"], ctx.prev)   // rollback (ctx tipado por inferencia)
  },
  onSettled: () => qc.invalidateQueries({ queryKey: ["posts"] }),
})
```

## ¿Zustand o TanStack Query? (no mezclarlos a lo loco)
| Estado | Herramienta | Ejemplo |
|---|---|---|
| Datos del servidor (caché, revalidación) | **TanStack Query** | lista de facturas, perfil |
| Estado local de UI (epímero) | `useState` / contexto chico | modal abierto, tab activa |
| Estado cliente global complejo | **Zustand** | carrito, preferencias, editor multi-panel |

Regla: si viene del servidor, es Query. Si solo vive en la pantalla, es Zustand/state. Nada vive en Redux salvo que ya tengas esa deuda.

## Partir el bundle (que el primer paint sea rápido)
```tsx
const Settings = React.lazy(() => import("./features/settings/SettingsPage"))
// <Suspense fallback={<Spinner/>}><Settings/></Suspense>
```
- Rutas pesadas (reportes, gráficas) = lazy siempre.
- Revisa el tamaño: `bunx vite build --mode production` y ojo al warning de chunk >500kB.

## Listas largas: virtualiza
```bash
bun add @tanstack/react-virtual
```
```tsx
const rowVirtualizer = useVirtualizer({ count: rows.length, getScrollElement: () => parentRef.current!, estimateSize: () => 44 })
// renderiza SOLO las filas visibles (cientos → ~20 nodos DOM)
```

## PWA mínima (instalable y offline básico)
```bash
bun add -d vite-plugin-pwa
```
```ts
// vite.config.ts (resumen): VitePWA({ registerType: "autoUpdate", manifest: { name: "...", display: "standalone" } })
```
Con eso la app se instala en el móvil y cachea el shell; las respuestas de API siguen yendo a red (no cachees datos privados por defecto).

## Accesibilidad práctica (lo que audita Lighthouse + humanos)
- [ ] Todo clicable es `<button>`/`<a>` real (nada de `<div onClick>`)
- [ ] Iconos-botón con `aria-label`; imágenes informativas con `alt` real
- [ ] Foco visible siempre (`focus-visible:ring-2` en Tailwind; nunca `outline-none` a secas)
- [ ] Diálogos/modales con foco atrapado y cierre por `Escape` (shadcn/Radix ya lo trae)
- [ ] Contraste AA: texto normal ≥4.5:1; no dependas solo del color para estados (usa icono/texto)
- [ ] `prefers-reduced-motion`: apaga animaciones decorativas si el sistema lo pide

## Debug de rendimiento front en 2 minutos
```bash
bunx lighthouse http://localhost:5173 --view   # LCP/CLS/TBT y qué los causa
```
Síntoma→arreglo rápido: LCP alto = hero/imagen pesada o fuente bloqueante · CLS alto = imágenes sin dimensiones · TBT alto = JS de más en el primer paint (lazy-load arriba).

Siguiente → [24 - AppSec Practico para Devs](<24 - AppSec Practico para Devs.md>)
