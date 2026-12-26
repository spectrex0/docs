---
tags: [tokyo-blue/devstack, expo, mobile, react-native]
created: 2026-12-10
---
# 12 — Expo Mobile reutilizando el mismo stack

> [!abstract] La gracia del monorepo
> Tu app móvil (Expo/React Native) puede compartir con web y API los
> **schemas Zod** (`packages/shared`) y el cliente **Eden Treaty** tipado.
> Un solo contrato, tres clientes. Ideal si tu producto vivirá en web + móvil
> (el caso E-NODE).

## Crear la app dentro del monorepo
```bash
bunx create-expo-app@latest apps/mobile --template blank-typescript
cd apps/mobile
bunx expo install expo-secure-store @tanstack/react-query
```

## Metro en monorepo (obligatorio para ver `packages/shared`)
Sin esto Metro no encuentra el paquete compartido fuera de `apps/mobile`:
```ts
// apps/mobile/metro.config.ts
import { getDefaultConfig } from "expo/metro-config"
import path from "node:path"

const projectRoot = import.meta.dirname
const workspaceRoot = path.resolve(projectRoot, "../..")

const config = getDefaultConfig(projectRoot)
config.watchFolders = [workspaceRoot]
config.resolver.nodeModulesPaths = [
  path.resolve(projectRoot, "node_modules"),
  path.resolve(workspaceRoot, "node_modules"),
]
export default config
```
> [!note] Metro en TS
> Expo reciente carga `metro.config.ts` (instala `typescript` en el proyecto).
> Si tu versión exacta solo acepta `.js`, el mismo contenido renombrado funciona igual.

## Eden Treaty en React Native (token Bearer, NO cookies)
En móvil no hay cookie jar fiable como en web: la sesión va como
`Authorization: Bearer` y el token se guarda en **SecureStore** (Keychain/Keystore).
```ts
// apps/mobile/src/lib/api.ts
import { treaty } from "@elysiajs/eden"
import * as SecureStore from "expo-secure-store"
import type { App } from "../../../api/src/index"

const API_URL = process.env.EXPO_PUBLIC_API_URL ?? "http://192.168.1.50:3000"

export const api = treaty<App>(API_URL, {
  fetcher: async (url, init) => {
    const token = await SecureStore.getItemAsync("auth-token")
    return fetch(url, {
      ...init,
      headers: {
        ...(init?.headers as Record<string, string> | undefined),
        ...(token ? { Authorization: `Bearer ${token}` } : {}),
      },
    })
  },
})
```

## Login móvil en el back: devolver el token en JSON (nueva ruta)
La ruta web deja la cookie httpOnly; en móvil necesitas el token en el body:
```ts
.post("/auth/mobile/login", async ({ body, jwt }) => {
  const user = await verifyUser(body.email, body.password)
  if (!user) return { status: 401, message: "credenciales invalidas" }
  const token = await jwt.sign({ sub: user.id, email: user.email })
  const { passwordHash: _, ...pub } = user
  return { token, user: pub }
}, { body: LoginSchema })
```
Y en el front web/móvil el tipo sale solo vía Eden: `api.auth.mobile.login.post(...)`.

## Datos igual que en web (TanStack Query)
Mismo patrón de [05 - Frontend React Vite TS](<05 - Frontend React Vite TS.md>): `useQuery` + `api.…` de Eden.
El `QueryClient` se crea igual; en RN no hay `window`, todo es JS estándar.

## Variables de entorno en Expo
- Solo se expone al bundle lo que empiece con `EXPO_PUBLIC_` (ej. `EXPO_PUBLIC_API_URL`).
- **Nunca** secretos en el cliente (todo `.env` de Expo viaja dentro de la app).
- En móvil físico, `localhost` apunta al propio teléfono: usa la IP LAN de tu
  PC (la misma de la barra: tu watcher la detecta) o un túnel (ver [13 - Servicios Gratis sin Tarjeta](<13 - Servicios Gratis sin Tarjeta.md>)).

## Build y distribución
```bash
bunx eas-cli@latest build -p android --profile preview   # binario en la nube (plan free: minutos limitados/mes)
bunx eas-cli@latest build -p android --profile development
```
- **Expo Go** sirve para iterar rápido, pero **no** carga módulos nativos custom:
  para eso (SecureStore sí viene incluido) usa *development build*.
- `eas build --local` compila en tu máquina: $0 en créditos, pero necesitas
  Android SDK/Xcode instalados y espacio.
- iOS real exige Mac o EAS/repo de Apple con cuenta ($99/año Apple Developer):
  en JS puro, limítate a Android + web y deja iOS para EAS cuando toque.

## Errores típicos en móvil
| Síntoma | Causa | Arreglo |
|---|---|---|
| Metro no encuentra `@tokyo/shared` | falta `metro.config.js` de arriba | revisa watchFolders + nodeModulesPaths y reinicia Metro con `bunx expo start -c` |
| `Network request failed` al loguear | IP `localhost` en el teléfono | `EXPO_PUBLIC_API_URL` con la IP LAN de tu PC (o túnel) |
| Token no persiste | guardaste la cookie web en vez del Bearer | guarda `data.token` en SecureStore y reinjecta con el fetcher de arriba |
| Módulo nativo “no encontrado” en Expo Go | no es Expo Go-compatible | development build con EAS |

Volver al índice → [00 - MOC Backend Frontend](<00 - MOC Backend Frontend.md>)
