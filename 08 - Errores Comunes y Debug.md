---
tags: [tokyo-blue/devstack, debug, troubleshooting]
created: 2026-12-10
---
# 08 — Errores Comunes y Debug

> [!abstract] Síntoma → causa → arreglo
> Busca tu error textual con `Ctrl+F`. Casi todo aquí es: env equivocada,
> cliente Prisma viejo, cookie/CORS, o tipos de Eden desincronizados.

## Prisma + Mongo
| Síntoma / código | Causa probable | Arreglo |
|---|---|---|
| `P1001 Can't reach database server` | Mongo apagado, puerto mal o `authSource` incorrecto en la URI | `docker compose up -d mongo`; URI local con `?authSource=admin` si hay root user; en Docker usa host `mongo`, no `localhost` |
| `Environment variable not found: DATABASE_URL` | falta `.env` o está en otra carpeta | `.env` en la raíz del proyecto (o donde corre Prisma); comillas en la URI si lleva `mongodb+srv://` con caracteres especiales |
| `P2002` unique constraint | otro registro con el mismo `@unique` (típico: email) | captura el error y devuelve 409; revisa duplicados con `db.user.find({email})` en mongosh |
| `P2025 Record to update not found` | el `id` no existe (o no es ObjectId válido) | valida el id con Zod `^[0-9a-fA-F]{24}$` antes de la query; distingue 404 real |
| Prisma no ve el campo nuevo | falta regenerar cliente | `bunx prisma db push` **y** `bunx prisma generate`; reinicia el proceso |
| “Invalid ObjectId” raro | pasas un string con espacios o id numérico | recorta y valida el param; en Mongo todo id es `String @db.ObjectId` |
| Duplicados pese a `@unique` | el índice no se creó | `bunx prisma db push` y verifica con `db.user.getIndexes()` en mongosh |
| Studio abre pero vacío | conectaste a otra DB | revisa el nombre en la URI (`/tokyo-app`) vs `show dbs` |

## Elysia + Eden + Auth
| Síntoma | Causa probable | Arreglo |
|---|---|---|
| Eden: todo es `any` / métodos no existen | creaste **dos** instancias de `app` o el front importa un `App` viejo | una sola `export const app`; `export type App = typeof app`; reinicia TS server del editor |
| Front 401 siempre tras login OK | la cookie no viaja | front: `credentials: "include"`; back: CORS `credentials: true` + origen exacto `http://localhost:5173` (no `*`) |
| Cookie no se guarda | `sameSite`/`secure` mal para http local | en dev http: `sameSite: "lax"`, sin `secure`; en prod HTTPS: `secure: true` |
| `jwt.verify` devuelve `false` siempre | secreto distinto al firmar/verificar o token expirado (`exp`) | mismo `JWT_SECRET` en todo el proceso; revisa `exp: "7d"` del plugin |
| Rutas protegidas responden 200 sin sesión | el guard no está en esa instancia | el guard debe ir con `.use(requireAuth)` **en la misma cadena** que registra las rutas |
| `set PAYLOAD ... not valid` (Metasploit) | nombre de payload inexistente en esa versión | `msfvenom --list payloads \| grep <patrón>` y usa un nombre exacto de la lista |
| Puerto 3000 ocupado | otra instancia Vite/API quedó viva | `ss -tulpn \| grep :3000` → mata ese PID o cambia el puerto |

## Bun / TypeScript / Vite
| Síntoma | Causa probable | Arreglo |
|---|---|---|
| `Cannot find module '@/...'` | alias no mapeado en el tsconfig *de esa app* | `paths` en el tsconfig correcto + reiniciar TS server |
| Vite compila pero `tsc` truena | Vite no chequea tipos | corre `bunx tsc --noEmit` aparte (y en CI) |
| Hot-reload no aplica un cambio | import raro o `.env` editado en caliente | reinicia el proceso dev; Bun `--hot` recarga código, no siempre env |
| Un paquete del registro falla solo en Bun | binario nativo/API interna de otro runtime | prueba `bun --bun run <script>`; si persiste, aísla ese servicio tras tu API (TypeScript) como proceso externo |
| `EADDRINUSE` en Vite y API a la vez | 5173/3000 tomados por procesos viejos | `ss -tulpn` y limpieza de procesos huérfanos |

## Mongo en Atlas (nube)
| Síntoma | Causa | Arreglo |
|---|---|---|
| `P1001` solo desde el VPS | IP del servidor no está en Network Access | whitelist de Atlas (tu egress/proxy) o `0.0.0.0/0` **solo** para pruebas cortas |
| URI `mongodb+srv://` falla en Prisma local | comillas/caracteres sin URL-encode en password | encodea la contraseña o entrecomilla el valor en `.env` |

## Receta de debug en 60 segundos
1. Lee el ** primer error real** (los de abajo suelen ser cascada).
2. `curl -v` al endpoint exacto (headers + status + body) — separa “red” de “lógica”.
3. `bunx prisma studio` / mongosh: ¿los datos están como crees?
4. Revisa `.env` que *realmente* carga el proceso (`echo $DATABASE_URL` disfrazado: solo muestra host/db).
5. Reinicia TS server del editor y el proceso dev. El 50% de los fantasmas mueren ahí.

## Metodología general de debug (cualquier lenguaje)

### Leer un stack trace
- El **primer** error del output suele ser el real; los de abajo son cascada.
- Busca el frame más profundo que sea **tu** código (`at src/...`); lo demás es ruido de librerías.
- Copia el mensaje exacto a Google sin rutas locales ni datos personales.

### Aislar por capas
```text
1. Cliente (navegador, app, script)
2. Red (DNS, proxy, CORS, firewall, VPN)
3. API (validación, lógica, permisos)
4. Base de datos
5. Entorno (env, versiones, permisos, disco)
```
`curl -v` al endpoint exacto separa 2 de 3: si curl funciona y el front no, el problema es CORS/cookies/fetch, no el backend.

### Bisección
- Comenta la mitad, reproduce, repite hasta aislar la línea.
- Regresiones: `git bisect start; git bisect bad; git bisect good COMMIT` te señala el commit culpable.

### CORS explicado rápido
- CORS lo aplica **el navegador**, no el servidor.
- `Origin: http://localhost:5173` debe estar permitido exacto (no `*` si usas cookies).
- Con credenciales: `Access-Control-Allow-Credentials: true` **y** origen explícito.
- Preflight `OPTIONS` debe responder 2xx con `Allow-Methods` y `Allow-Headers`.
- curl ignora CORS: si curl pasa y el navegador no, es CORS.

### Códigos HTTP
```text
400 input inválido     401 no autenticado     403 autenticado sin permiso
404 no existe          409 conflicto (P2002)  422 validación semántica
429 rate limit         500 bug del server     502/504 gateway caído
```

### Logging útil
- Niveles: `debug` en dev, `info`/`warn` en prod.
- Nunca loguees contraseñas, tokens ni cookies completas.
- Un `request-id` por petición hace los logs correlacionables.

### Herramientas
| Herramienta | Para qué |
|---|---|
| `curl -v` + `jq` | Ver exactamente qué viaja |
| `ss -tulpn` | Quién escucha en qué puerto |
| `docker logs -f` | Contenedor |
| Chrome DevTools → Network/Application | Requests y cookies del front |
| `bun --inspect` / `node --inspect` | Debugger con breakpoints |
| `tcpdump -i any port 3000` | Paquetes reales |
| `git bisect` | Cazar regresiones |
| `strace -p PID` | Syscalls de un proceso (Linux) |

### Checklist cuando "no funciona"
1. ¿Qué esperaba que pasara? ¿Qué pasó?
2. ¿Desde cuándo? ¿Qué cambió? (`git log`, `.env`, versiones)
3. ¿Error visible o silencio total? (silencioso = catch vacío o promesa sin await)
4. ¿Reproducible en un comando mínimo?
5. ¿Funciona en otro entorno (curl, otro cliente, otra máquina)?
6. Revisa disco (`df -h`) y memoria (`free -m`): lleno/sin RAM también rompe cosas.

Volver al índice → [[00 - MOC Backend Frontend]]
