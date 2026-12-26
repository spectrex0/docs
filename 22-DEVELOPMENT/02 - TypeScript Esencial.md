---
tags: [tokyo-blue/devstack, typescript]
created: 2026-12-10
---
# 02 — TypeScript Esencial (para Bun + Elysia + React)

> [!abstract] Objetivo
> TypeScript que **ayuda** en vez de pelear: `strict` activado, cero `any`
> innecesario y tipos derivados de tus schemas Zod (una sola fuente de verdad).

## `tsconfig.json` recomendado (backend Bun/Elysia)
```jsonc
{
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "bundler",          // clave con Bun/Vite
    "target": "ESNext",
    "lib": ["ESNext"],
    "types": ["bun-types"],                  // o instala @types/bun
    "strict": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "noUncheckedIndexedAccess": true,        // arr[0] puede ser undefined: te obliga a pensar
    "exactOptionalPropertyTypes": true,      // cuidado: prop? != prop: undefined
    "baseUrl": ".",
    "paths": { "@/*": ["./src/*"], "@shared/*": ["./packages/shared/src/*"] }
  },
  "include": ["src"]
}
```
Para frontend Vite: `"lib": ["ESNext", "DOM", "DOM.Iterable"]`, `"jsx": "react-jsx"`,
`"moduleDetection": "force"`, `"noEmit": true` (Vite transpila, `tsc` solo chequea).

> [!tip] Dos tsconfigs cuando el tiempo apremia
> `tsconfig.json` raíz con paths/comunes + `extends` por app (`apps/api`, `apps/web`)
> variando solo `lib`, `types` y `include`. Ver [06 - Full-Stack Elysia Eden Prisma](<06 - Full-Stack Elysia Eden Prisma.md>).

## Lo que más rinde (patrones que usarás a diario)

### 1) `satisfies`: valida sin perder el tipo literal
```ts
const routes = { home: "/", login: "/login" } as const
type Route = keyof typeof routes          // "home" | "login" (literal)
const cfg = { port: 3000 } satisfies Record<string, number>
```

### 2) Uniones discriminadas (respuestas de API perfectas)
```ts
type Result<T> =
  | { ok: true; data: T }
  | { ok: false; error: string; code: number }

async function getUser(id: string): Promise<Result<User>> { /* ... */ }
const r = await getUser("1")
if (r.ok) console.log(r.data.name)   // TS estrecha el tipo solo dentro del if ✅
```

### 3) Utilidades que vienen de fábrica
```ts
type User = { id: string; name: string; email: string; passwordHash: string }
type PublicUser = Omit<User, "passwordHash">       // para respuestas API
type CreateUser = Pick<User, "name" | "email">     // para inputs
type PartialUser = Partial<User>                    // todo opcional (PATCH)
type Roles = Partial<Record<"admin" | "editor", boolean>>
```

### 4) Genéricos cortos y útiles
```ts
function first<T>(arr: readonly T[]): T | undefined { return arr[0] }
function wrap<T extends { id: string }>(items: T[]) { /* ... */ }
```

### 5) Zod = tipos gratis (la integración estrella)
Define el schema **una vez** en `packages/shared` y deriva todo:
```ts
import { z } from "zod"
export const CreateUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(2),
  password: z.string().min(8),
})
export type CreateUserInput = z.infer<typeof CreateUserSchema>   // el tipo SALE del schema
```
Sirve igual en Elysia (validación) y en el front (react-hook-form). Ver [03 - Elysia.js Backend](<03 - Elysia.js Backend.md>) y [05 - Frontend React Vite TS](<05 - Frontend React Vite TS.md>).

### 6) `as const`, enums y literales
```ts
export const ROLES = ["admin", "editor", "viewer"] as const
export type Role = (typeof ROLES)[number]   // "admin" | "editor" | "viewer"
```

## Errores típicos (y el arreglo rápido)
| Síntoma | Causa típica | Arreglo |
|---|---|---|
| `Cannot find module '@/...'` | paths sin mapear en ese tsconfig | revisa `paths` + reinicia el server de TS |
| `implicitly has any` | función/objeto sin anotar | anota el retorno o usa `satisfies` |
| Import JS sin tipos | paquete sin `.d.ts` | `bun add -d @types/<paquete>` o declara módulo mínimo |
| `Object is possibly undefined` | `noUncheckedIndexedAccess` | guarda con `if (!x) return` o `arr[0]!` si estás *seguro* |
| `ECMAScript imports/exports cannot be written in a CommonJS file under 'verbatimModuleSyntax'` | el `package.json` más cercano no declara `"type": "module"` y el archivo se trata como CJS | `bun pkg set type=module` en ese `package.json` (+ `"module": "ESNext"`, `"moduleResolution": "bundler"` en tsconfig); en monorepo va en el `package.json` de *cada app* |

## Comandos TS con Bun
```bash
bunx tsc --noEmit              # typecheck sin emitir (lo que correrás en CI)
bun add -d typescript @types/bun
bunx tsc --init                # genera un tsconfig plantilla
```

## Reglas de oro (resumen pegajoso)
1. `strict: true` siempre. `any` solo en fronteras (respuesta cruda de una librería rara) y con comentario del porqué.
2. Deriva tipos de schemas/datos (`z.infer`, `typeof`) en vez de redeclararlos.
3. Respuestas de API como uniones discriminadas (`ok/error`) — el front agradece.
4. `satisfies` > tipos explícitos en objetos-config.

Siguiente → [03 - Elysia.js Backend](<03 - Elysia.js Backend.md>)
