---
tags: [tokyo-blue/devstack, cheat-sheet, comandos]
created: 2026-12-10
---
# 07 — Trucos y Comandos (cheat sheet del stack)

> [!tip] Cómo usar esta nota
> Es tu chuleta de bolsillo: busca con `Ctrl+F` por la herramienta.
> Todo verificado contra Bun 1.3 + Elysia 1.x + Prisma + Mongo 7.

## Bun (runtime + paquetes)
```bash
bun --version
bun init | bun create <template> <dir>
bun add <pkg>            bun add -d <pkg>     # prod / dev
bun remove <pkg>         bun update
bun install              bun pm ls            # árbol
bunx <bin>               # ejecutable efímero, sin instalar
bun run <script>         bun run dev
bun --hot src/index.ts   # Elysia con hot-reload
bun test                 # tests (bun:test)
bun build src/index.ts --outdir dist
bun build --compile src/index.ts --outfile server   # binario único
bun --inspect src/index.ts  # debugger (Chrome DevTools en :6499)
```

## TypeScript
```bash
bunx tsc --noEmit                 # el typecheck que usarás siempre
bunx tsc --init                   # plantilla
bun add -d typescript @types/bun  # por proyecto
```
- `satisfies`, `as const`, uniones discriminadas, derivados de Zod: [02 - TypeScript Esencial](<02 - TypeScript Esencial.md>)

## Elysia (dev diario)
```bash
bun --hot src/index.ts                 # API con autorecarga
bun run dev                            # si el template trae script dev
curl -s localhost:3000/ping | jq      # humo rápido
curl -s localhost:3000/swagger         # docs OpenAPI en el navegador
ss -tulpn | grep :3000                 # ¿quién ocupa el puerto?
bun build --compile src/index.ts --outfile server && ./server
```

## Prisma + Mongo
```bash
bunx prisma init --datasource-provider mongodb
bunx prisma db push                    # Mongo: SIN migraciones, esto manda
bunx prisma generate                   # tras cambiar schema.prisma
bunx prisma studio                     # UI en http://localhost:5555
bunx prisma validate                   # valida el schema sin tocar la DB
bun run prisma/seed.ts                 # tu seed (script en package.json "seed")
docker compose up -d mongo             # Mongo local
mongosh "mongodb://u:p@localhost:27017/db?authSource=admin"
```

## Consultas rápidas (TypeScript/Prisma; mongosh solo para inspeccionar)
```ts
// db = tu PrismaClient singleton (ver [[04 - MongoDB y Prisma]])
import { db } from "./lib/db"

await db.user.findMany({ take: 5 })
await db.user.findUnique({ where: { email: "a@b.com" } })
await db.user.count()
await db.user.create({ data: { email: "a@b.com", name: "Nuevo", passwordHash: "..." } })
await db.user.update({ where: { email: "a@b.com" }, data: { name: "Nuevo" } })
await db.user.delete({ where: { email: "a@b.com" } })
```
Inspección puntual con la shell `mongosh` de Mongo (no es código de tu proyecto):
```bash
mongosh "mongodb://u:p@localhost:27017/tokyo-app?authSource=admin" --eval 'db.user.getIndexes()'
mongosh "mongodb://u:p@localhost:27017/tokyo-app?authSource=admin" --eval 'db.runCommand({ ping: 1 })'
mongosh "mongodb://u:p@localhost:27017/tokyo-app?authSource=admin" --eval 'db.user.createIndex({ email: 1 }, { unique: true })'   # o @@unique en Prisma + db push
```

## Frontend (Vite/React)
```bash
bun create vite@latest web -- --template react-ts
bun add @tanstack/react-query react-hook-form @hookform/resolvers zod
bun add -d tailwindcss @tailwindcss/vite
bun run dev      # :5173
bun run build    # dist/ listo para servir
bunx tsc --noEmit
bun preview      # sirve el build local para probar
```

## Docker (lo mínimo que necesitas)
```bash
docker compose up -d            # levanta todo (mongo, api…)
docker compose logs -f api      # logs en vivo de un servicio
docker compose down             # para (datos persisten en el volumen)
docker compose down -v          # para y BORRA volúmenes (mongo-data incluida)
docker ps                       # contenedores corriendo
docker exec -it tokyo-mongo mongosh -u tokyo -p tokyo123 --authenticationDatabase admin
```

## Trucos transversales (los que de verdad ahorran horas)
| Situación | Truco |
|---|---|
| Puerto ocupado al arrancar la API | `ss -tulpn \| grep :3000` → mata ese PID o cambia `LPORT`/puerto |
| Hot-reload no toma un cambio | reinicia el proceso (`--hot` no siempre recarga `.env`/imports raros) |
| Tipos Eden desactualizados | reinicia el *TypeScript server* del editor (Cmd/Ctrl+Shift+P → Restart TS Server) |
| Prisma no ve cambios de schema | `bunx prisma generate` + reiniciar el proceso (cliente cacheado) |
| Cookie de sesión no persiste | front con `credentials: "include"` + CORS `credentials: true` + origen exacto |
| Passwords en el back | `Bun.password.hash()` (argon2) — nunca `crypto` casero ni texto plano |
| Respuestas lentas con Prisma | `select:` solo los campos necesarios + índices (`@@index`) en los filtros frecuentes |
| Listados enormes | pagina siempre (`take`/`skip` o cursor por `createdAt`+`id`) |
| Debug rápido en Bun | `bun --inspect` + Chrome `chrome://inspect`; o `console.log` con `util.inspect` |
| Build lento en Docker | copia primero `package.json`+lock, `bun install`, *luego* el código (capas de caché) |

## Seguridad mínima (checklist pegajosa)
- [ ] `.env` en `.gitignore`; secretos solo en el host (Atlas/VPS), nunca en git
- [ ] CORS con lista blanca de orígenes cuando uses cookies credenciales
- [ ] Cookies `httpOnly`, `sameSite=lax` (o `strict`), `secure` tras HTTPS
- [ ] Rate-limit en login/registro contra brute-force
- [ ] `passwordHash` jamás sale en respuestas (utilidad `publicUser`)
- [ ] Mongo **nunca** expuesto a internet sin auth ni firewall (Atlas: IP whitelist)

## Backups de Mongo (mongodump / mongorestore)
```bash
# Backup completo de la DB a una carpeta con fecha
mongodump --uri="mongodb://USER:PASS@localhost:27017/tokyo-app?authSource=admin" \
  --out=./backups/2026-12-10

# Restore (¡--drop BORRA las colecciones destino antes de restaurar!)
mongorestore --uri="mongodb://USER:PASS@localhost:27017/tokyo-app?authSource=admin" \
  --drop ./backups/2026-12-10
```
> [!warning] Prueba el restore en una DB vacía al menos una vez
> Antes de necesitarlo en serio. En Atlas usa además los snapshots automáticos del cluster.

Siguiente → [08 - Errores Comunes y Debug](<08 - Errores Comunes y Debug.md>)
