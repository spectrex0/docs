---
tags: [tokyo-blue/devstack, verificacion, debug, setup]
created: 2026-12-10
---
# 38 — Verificación de base sana (smoke test completo)

> [!abstract] La rutina de 2 minutos que prueba que TODO el stack base responde
> Corre esto tras [36 - Bases desde Cero Bun TypeScript Elysia](<36 - Bases desde Cero Bun TypeScript Elysia.md>) y
> [37 - Bases Mongo Prisma y Frontend](<37 - Bases Mongo Prisma y Frontend.md>). Cada línea tiene salida esperada.

## Secuencia de verificación (copia y pega en orden)
```bash
# 1) Runtime y tipos
bun --version                          # 1.3.x
bunx tsc --noEmit                      # sin salida = OK (en api y en web)

# 2) Base de datos viva
docker compose ps                      # mongo "Up"
docker exec -it tokyo-mongo mongosh -u tokyo -p tokyo123 --authenticationDatabase admin \
  --eval 'db.runCommand({ ping: 1 })'  # → { ok: 1 }

# 3) API levantada (otra terminal: bun run --cwd apps/api dev)
curl -s localhost:3000/health          # → {"ok":true}

# 4) Flujo auth completo con cookie-jar (registro → login → /me)
curl -s -c /tmp/cj.txt -H 'content-type: application/json' \
  -d '{"email":"demo@tokyo.local","name":"Demo","password":"password123"}' \
  localhost:3000/auth/register
curl -s -b /tmp/cj.txt -c /tmp/cj.txt -H 'content-type: application/json' \
  -d '{"email":"demo@tokyo.local","password":"password123"}' \
  localhost:3000/auth/login
curl -s -b /tmp/cj.txt localhost:3000/auth/me
# → el JSON del usuario SIN passwordHash

# 5) Front levantado (otra terminal: bun run --cwd apps/web dev)
curl -s localhost:5173 | head -5       # → HTML de Vite con <title> de tu app
```

## Tabla de fallos de primer arranque (síntoma → arreglo)
| Síntoma | Causa típica | Arreglo |
|---|---|---|
| `bun: command not found` | terminal abierta antes de instalar Bun | terminal nueva o `export PATH="$HOME/.bun/bin:$PATH"` |
| `Cannot find type definition file for 'bun-types'` | types viejo instalado | usa `@types/bun` y `"types": ["bun"]` en tsconfig |
| `EADDRINUSE :3000` | quedó una API anterior corriendo | `ss -tulpn \| grep :3000` (o `:5173`) → mata ese PID |
| `PrismaClientInitializationError` / `environment variable not found` | falta `.env` o está en otra carpeta | `.env` junto al `schema.prisma` y con `DATABASE_URL` válida; reinicia el proceso |
| `P1001 Can't reach database server` | Mongo apagado o URI con `authSource` equivocado | `docker compose ps`; local con root: `?authSource=admin`; no uses `localhost` dentro de contenedores (usa `mongo`) |
| `docker: permission denied` | tu usuario no está en el grupo docker | `sudo usermod -aG docker "$USER"` + **reloguear** (o `newgrp docker` ya) |
| `db push` OK pero el código no ve el modelo nuevo | cliente sin regenerar / proceso viejo | `bunx prisma generate` y reinicia la API |
| Vite carga pero las llamadas dan 404 | el proxy `/api` no coincide con tus rutas | o la API escucha en otro puerto: revisa `vite.config.ts` y el prefijo real de rutas |
| Cookie no persiste entre login y /me (curl) | no guardaste cookies en el jar | usa `-c` y `-b` con el mismo archivo en login **y** en `/me` (paso 4 arriba) |
| Eden/tipos de API desactualizados en el editor | TS server con el tipo viejo cacheado | reinicia el TS server del editor (paleta de comandos) |
| `ECMAScript imports/exports cannot be written in a CommonJS file under 'verbatimModuleSyntax'` | falta `"type": "module"` en el `package.json` más cercano al archivo | `bun pkg set type=module` ahí (en monorepo, en el `package.json` de cada app) y deja `"module": "ESNext"` + `"moduleResolution": "bundler"` en tsconfig |

## La base está sana cuando (todo junto, sin excepciones)
- [ ] `bun --version` + `tsc --noEmit` limpios en api y web
- [ ] Mongo responde ping y tiene 1 usuario del seed
- [ ] `/health` 200 y flujo registro→login→`/me` con JSON sin `passwordHash`
- [ ] Front en `:5173` sirve el HTML y, con credenciales del seed, entra al dashboard

Con esto verde, tu base está lista para crecer **sin** arrastrar problemas de
setup: a partir de aquí todo lo demás del stack son notas 00–35 de esta sección.

Volver al índice → [00 - MOC Backend Frontend](<00 - MOC Backend Frontend.md>)
