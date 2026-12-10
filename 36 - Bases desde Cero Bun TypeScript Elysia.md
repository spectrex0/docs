---
tags: [tokyo-blue/devstack, bases, setup, bun, typescript, elysia]
created: 2026-12-10
---
# 36 — Bases desde cero: Bun + TypeScript + Elysia

> [!abstract] De máquina pelada a `curl localhost:3000` en minutos
> Secuencia ordenada y verificable paso a paso. El detalle de cada herramienta
> vive en [01 - Bun Runtime](<01 - Bun Runtime.md>), [02 - TypeScript Esencial](<02 - TypeScript Esencial.md>) y [03 - Elysia.js Backend](<03 - Elysia.js Backend.md>);
> aquí solo importa el **orden correcto** y qué salida esperar en cada paso.

## Paso 0 — Chequeo de prerequisitos
```bash
uname -a                 # Linux x86_64 esperado
git --version            # git necesario para clonar y para bun create
command -v curl          # lo usa el instalador de Bun
```

## Paso 1 — Instalar Bun (y verificarlo en una terminal NUEVA)
```bash
curl -fsSL https://bun.sh/install | bash
```
El instalador agrega `BUN_INSTALL` y el PATH a tu `.zshrc`/`.bashrc`.
**Abre una terminal nueva** (o `source ~/.zshrc`) y verifica:
```bash
bun --version            # ej: 1.3.x
which bun                # ~/.bun/bin/bun
bun --help | head -5
```
> [!warning] `bun: command not found` en la terminal actual
> Normal: esa shell nació antes de instalar Bun. Terminal nueva, o
> `export PATH="$HOME/.bun/bin:$PATH"` al momento. (Si tu distro trae Bun en repos,
> `sudo apt install bun` es la alternativa; verifica igual con `bun --version`.)

## Paso 2 — Base TypeScript desde cero (sin generador)
```bash
mkdir -p ~/hola-ts/src && cd ~/hola-ts
bun init -y                                    # crea package.json, tsconfig.json, index.ts, .gitignore
bun add -d typescript @types/bun               # TypeScript + tipos de Bun (proyecto-local)
bun pkg set type=module                        # ESM siempre: sin esto, verbatimModuleSyntax truena con los imports
rm -f index.ts                                 # trabajamos en src/
```
Reemplaza el `tsconfig.json` generado por la plantilla backend recomendada:
```jsonc
{
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "bundler",
    "target": "ESNext",
    "lib": ["ESNext"],
    "types": ["bun"],
    "strict": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "noUncheckedIndexedAccess": true,
    "baseUrl": ".",
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["src"]
}
```
> [!note] `@types/bun` vs `bun-types`
> El paquete actual de tipos es **`@types/bun`** (el viejo `bun-types` está
> deprecado): si `tsc` se queja de `bun-types`, cámbialo a `"types": ["bun"]`
> habiendo instalado `@types/bun`. Ver [08 - Errores Comunes y Debug](<08 - Errores Comunes y Debug.md>).

Crea `src/hola.ts` y deja el script de typecheck listo con `bun pkg set`:
```ts
// src/hola.ts
function saludar(nombre: unknown): string {
  return typeof nombre === "string" && nombre.length > 0 ? `Hola, ${nombre}` : "Hola, mundo"
}
console.log(saludar("tokyo"))
```
```bash
bun pkg set scripts.typecheck="tsc --noEmit"
bun pkg set scripts.dev="bun --hot src/hola.ts"
bun run src/hola.ts        # → Hola, tokyo (ejecuta TS directo, sin compilar)
bun run typecheck          # → sin salida = tipos OK
```

## Paso 3 — Base Elysia (manual, sin plantilla)
```bash
mkdir -p ~/hola-api/src && cd ~/hola-api
bun init -y
bun add elysia
bun add -d typescript @types/bun
cp ../hola-ts/tsconfig.json ./tsconfig.json      # reusa la plantilla del paso 2
```
```ts
// src/index.ts
import { Elysia } from "elysia"

export const app = new Elysia()
  .get("/", () => "Hola TOKYO BLUE")
  .get("/health", () => ({ ok: true }))
  .listen(3000)

console.log(`API en http://localhost:${app.server?.port}`)
```
```bash
bun pkg set scripts.dev="bun --hot src/index.ts"
bun run dev                # terminal 1 — deja la API corriendo
curl -s localhost:3000/health   # terminal 2 → {"ok":true}
curl -s localhost:3000/         # → Hola TOKYO BLUE
```
> [!tip] Atajo oficial
> `bun create elysia ./api` genera lo mismo con plantilla lista para extender.
> Manual como arriba es mejor para entender qué hace cada pieza la primera vez.

## Árbol resultante (base sana)
```
hola-api/
├── package.json          # deps: elysia + scripts dev/typecheck
├── tsconfig.json         # strict + bundler + paths @/*
├── .gitignore            # node_modules, .env, dist…
└── src/
    └── index.ts          # app Elysia exportada (export type App va aquí)
```

## Checklist del paso 3
- [ ] `bun --version` responde en terminal nueva
- [ ] `bun run typecheck` sale sin errores
- [ ] `curl localhost:3000/health` → `{"ok":true}`
- [ ] Tocar `src/index.ts` recarga sola (hot) sin reiniciar a mano

Siguiente → [37 - Bases Mongo Prisma y Frontend](<37 - Bases Mongo Prisma y Frontend.md>)
