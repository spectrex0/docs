---
tags: [tokyo-blue/devstack, frontend, react, vite]
created: 2026-12-10
---
# 05 — Frontend React + Vite + TypeScript (con Bun)

> [!info] Alcance
> SPA rápida con **Vite + React + TS**, Tailwind v4, cliente tipado contra
> Elysia con **Eden Treaty** y datos con **TanStack Query**. Si necesitas
> SSR/SEO, tu proyecto ECF-NODE-WEB (Next.js) es la ruta — esta nota es la SPA.

## Crear y correr
```bash
bun create vite@latest web -- --template react-ts
cd web
bun install
bun run dev            # http://localhost:5173 (Vite)
bun run build          # build de producción a dist/
bunx tsc --noEmit      # typecheck (Vite no chequea tipos al compilar)
```

## Tailwind v4 con Vite (sin tailwind.config)
```bash
bun add -d tailwindcss @tailwindcss/vite
```
```ts
// vite.config.ts
import tailwindcss from "@tailwindcss/vite"
export default defineConfig({ plugins: [react(), tailwindcss()] })
```
```css
/* src/index.css */
@import "tailwindcss";
```

## shadcn/ui (componentes propios, sin lock-in) — resumen
```bash
bunx shadcn@latest init        # elige style/tema; crea components.json + src/components/ui
bunx shadcn@latest add button card input   # trae solo lo que pides (código tuyo)
```
La gracia: el componente queda **en tu repo** (`src/components/ui/button.tsx`),
lo retocas cuando quieras. Rutas `@/components/...` salen de los `paths` del tsconfig.

## Cliente Eden Treaty (tipado sin escribir fetch)
Solo funciona si el back exporta `type App = typeof app` ([03 - Elysia.js Backend](<03 - Elysia.js Backend.md>)).
```ts
// src/lib/api.ts
import { treaty } from "@elysiajs/eden"
import type { App } from "../../../api/src/index"   // monorepo: ver nota de integración

export const api = treaty<App>("http://localhost:3000", {
  fetcher: (url, init) => fetch(url, { ...init, credentials: "include" }), // cookie JWT
})
```
```ts
const { data, error } = await api.users.get()
if (error) throw new Error(error.value.message)
```

## Datos con TanStack Query (la pareja natural de Eden)
```bash
bun add @tanstack/react-query
```
```tsx
// src/main.tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query"
const client = new QueryClient()
createRoot(rootEl).render(<QueryClientProvider client={client}><App /></QueryClientProvider>)
```
```tsx
// src/features/users/useUsers.ts
import { useQuery } from "@tanstack/react-query"
import { api } from "../../lib/api"

export function useUsers() {
  return useQuery({
    queryKey: ["users"],
    queryFn: async () => {
      const { data, error } = await api.users.get()
      if (error) throw new Error(error.value.message)
      return data
    },
  })
}
```
Mutaciones: `useMutation` + `queryClient.invalidateQueries({ queryKey: ["users"] })` al terminar.

## Formularios con los *mismos* schemas Zod del back
```bash
bun add react-hook-form @hookform/resolvers zod
```
```tsx
import { useForm } from "react-hook-form"
import { zodResolver } from "@hookform/resolvers/zod"
import { CreateUserSchema, type CreateUserInput } from "@shared/schemas"  // ¡el mismo del back!

const form = useForm<CreateUserInput>({ resolver: zodResolver(CreateUserSchema) })
```

## Routing
- **TanStack Router** si quieres rutas 100% tipadas (params/search tipados) — recomendada con este stack.
- **React Router** si vienes de ahí: funciona igual con Eden/Query.
Sea el que sea: rutas privadas = leer `/me` (sesión) en un guard del router y redirigir a `/login`.

## Variables de entorno y proxy en desarrollo
```ts
// .env (front) — Vite SOLO expone las que empiezan con VITE_
const API_URL = import.meta.env.VITE_API_URL ?? "http://localhost:3000"
```
Sin CORS en dev usando proxy de Vite:
```ts
// vite.config.ts
server: { proxy: { "/api": "http://localhost:3000" } }
```
Y en el back deja CORS solo para orígenes que listaste en producción.

## Estructura que recomiendo (feature-first)
```
src/
  main.tsx
  lib/            api.ts (Eden), query-client.ts, utils.ts
  features/       users/ · auth/ · posts/   (hook + componentes + schemas por feature)
  components/ui/  shadcn (no tocar salvo necesidad)
  routes/         páginas (o la carpeta de tu router)
```

## Trucos de front
- **Tipos gratis:** si Eden te subraya un campo, el back cambió — el error en build es tu mejor test.
- **`tsc --noEmit` en CI**: Vite compila aunque haya errores de tipos; el typecheck es tu red de seguridad.
- **Variables `VITE_`**: nunca pongas secretos ahí (van al bundle público). Solo URLs públicas del API.
- **Imágenes**: `bun build` + Vite las optimiza al vuelo; para media pesada sirve estáticos desde Elysia/Bun (`Bun.file`).

Siguiente: [07 - Trucos y Comandos](<07 - Trucos y Comandos.md>) · El proyecto entero junto: [06 - Full-Stack Elysia Eden Prisma](<06 - Full-Stack Elysia Eden Prisma.md>)
