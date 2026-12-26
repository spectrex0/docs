---
tags: [tokyo-blue/devstack, bun, runtime]
created: 2026-12-10
---
# 01 — Bun Runtime

> [!info] Qué es Bun
> Runtime + bundler + transpilador + package manager en un solo binario (Zig).
> Corre TypeScript **nativo sin compilar**, instala paquetes ~10-20× más
> rápido que otros gestores y trae `fetch`, servidor y test propios. Es el motor
> debajo de [03 - Elysia.js Backend](<03 - Elysia.js Backend.md>).

## Instalación y verificación
```bash
curl -fsSL https://bun.sh/install | bash   # o: sudo apt install bun (Kali)
bun --version        # 1.3.x va bien
bun --help
which bun
```

## Lo diario (90% de tu vida en Bun)
```bash
bun init                              # crea package.json + tsconfig + .gitignore
bun create elysia ./api               # plantilla Elysia lista (recomendado)
bun create vite@latest web -- --template react-ts

bun add lodash                        # dependencia normal
bun add -d typescript @types/bun      # devDependency (-d)
bun add elysia @elysiajs/cors         # varias de una
bun remove lodash                     # quitar
bun update                            # revisar ^ de package.json
bun install                           # instalar todo (usa bun.lockb/text)
bun pm ls                             # árbol de paquetes instalados
bunx <paquete>                        # ejecuta binario sin instalar (ejecutable efímero)
bunx tsc --noEmit                     # typecheck puntual sin instalar typescript local
```

## Correr código
```bash
bun run src/index.ts                  # ejecuta TS directo, sin build
bun src/index.ts                      # atajo equivalente
bun run dev                           # script "dev" del package.json
bun --hot src/index.ts                # hot-reload (lo clásico con Elysia)
bun --watch src/index.ts              # reinicia al guardar (alternativa simple)
bun run build                         # script build que definas tú
bun build src/index.ts --outdir dist  # bundlear de verdad
bun build --compile src/index.ts --outfile server  # UN solo binario ejecutable 🚀
./server                              # corre sin Bun instalado en destino
```

> [!tip] Truco de despliegue
> `bun build --compile` produce un binario único (con Bun embebido). Para una
> API Elysia es oro en un VPS chiquito: subes 1 archivo y corres.

## APIs nativas que ahorran dependencias
```ts
// Servidor HTTP rápido sin framework (Bun.serve)
Bun.serve({ port: 3000, fetch(req) { return new Response("hola") } });

// Password hashing nativo (argon2 via Bun.password)
const hash = await Bun.password.hash("secreto")
await Bun.password.verify("secreto", hash)

// SQL rápido y tipado sin ORM (bun:sqlite)
import { Database } from "bun:sqlite"
const db = new Database(":memory:")
db.query("create table t (id integer)").run()

// Variables de entorno tipadas de forma natural
const PORT = Number(process.env.PORT ?? 3000)

// Leer archivos / JSON / glob
const txt = await Bun.file("datos.txt").text()
const files = await Array.fromAsync(new Bun.Glob("src/**/*.ts").scan())
```

## `bun test` (test runner integrado, rapidísimo)
```bash
bun test                  # corre *.test.ts
bun test src/auth.test.ts # un archivo
bun test -t "login"       # filtra por nombre
bun test --watch
```
```ts
import { describe, test, expect } from "bun:test"
test("suma", () => { expect(1 + 1).toBe(2) })
```

## Monorepo con Bun workspaces (sin Turborepo al inicio)
```jsonc
// package.json raíz
{
  "name": "tokyo-app",
  "private": true,
  "workspaces": ["apps/*", "packages/*"],
  "scripts": {
    "dev": "bun run --filter '*' dev"   // si tu versión de bun soporta --filter
  }
}
```
> [!warning] Honestidad
> El soporte de `--filter` en workspaces varía por versión de Bun
> (1.2+ lo mejoró mucho). Si falla, arranca cada app con `bun run --cwd apps/api dev`
> en dos terminales tmux — simple y a prueba de balas.

## Compatibilidad de paquetes: qué vigilar
- La mayoría de paquetes del registro público funcionan en Bun; los que tocan
  **APIs internas de otros runtimes** (binarios nativos viejos) pueden fallar.
- Si un paquete falla en Bun, prueba `bun --bun run <script>` (fuerza el runtime Bun en binarios).
- `process.env` funciona; para rutas usa `import.meta.dir`, que es más Bun-idiomático que `__dirname`.

## Trucos que ahorran tiempo
| Truco | Comando / detalle |
|---|---|
| Script con shebang Bun | `#!/usr/bin/env bun` y ejecuta directo `./script.ts` |
| Ejecutar sin guardar en paquete | `bunx` (ej. `bunx prisma studio`) |
| Ver qué escucha un puerto | `ss -tulpn \| grep :3000` |
| Reinicio instantáneo post-crash | `bun --hot` ya reinicia solo |
| Medir arranque | `time bun src/index.ts` |
| Cache limpia si algo huele raro | `rm -rf node_modules bun.lockb && bun install` |

Siguiente → [02 - TypeScript Esencial](<02 - TypeScript Esencial.md>)
