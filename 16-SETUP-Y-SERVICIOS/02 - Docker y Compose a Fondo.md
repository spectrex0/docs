---
tags: [setup, docker, contenedores, devops]
created: 2026-12-14
---
# Docker y Compose a fondo

> [!abstract] Contenedores sin miedo: concepto, comandos que importan y compose real

## Modelo mental

```text
Dockerfile  →  imagen (inmutable)  →  contenedor (proceso)
                                     ↑
volume / bind mount  →  datos persistentes fuera del contenedor
network             →  cómo se hablan los contenedores
```

Un contenedor **no es una VM**: es un proceso aislado (namespaces + cgroups) sobre el mismo kernel.

## Comandos que de verdad usas

```sh
docker ps                          # corriendo
docker ps -a                       # incluidos los muertos (ver por qué murió uno)
docker logs -f --tail 100 mongo    # logs en vivo
docker exec -it mongo mongosh      # entrar a un contenedor
docker stats                      # CPU/RAM en vivo
docker inspect mongo | jq '.[0].State'
docker stop mongo && docker rm mongo
docker images && docker rmi IMAGE
```

## Limpieza (Docker se come el disco)

```sh
docker system df                          # cuánto ocupa
docker system prune -a --volumes           # destructivo: borra lo no usado
docker image prune -a                     # solo imágenes
docker volume prune                       # solo volúmenes huérfanos
```

Cuidado: `prune --volumes` puede borrar datos de bases de datos que querías.

## Volúmenes vs bind mount

| Tipo | Ejemplo | Cuándo |
|---|---|---|
| Volume | `-v datos_mongo:/data/db` | Datos gestionados por Docker (BD) |
| Bind mount | `-v $PWD/src:/app/src` | Código en desarrollo |
| tmpfs | `--tmpfs /tmp` | Basura temporal en RAM |

Los volúmenes sobreviven a `docker rm`; los bind mounts son solo carpetas del host.

## Redes

```sh
docker network create app-net
docker run -d --name db --network app-net mongo
docker run -d --name api --network app-net miapi
# dentro de la red se resuelve por nombre: mongodb://db:27017
```

`localhost` dentro de un contenedor es **el contenedor**, no el host. Para el host, en Linux: `host.docker.internal` no existe por defecto; usa `--add-host=host.docker.internal:host-gateway` o la IP del bridge.

## docker-compose.yml real

```yaml
services:
  mongo:
    image: mongo:7
    restart: unless-stopped
    ports:
      - "27017:27017"          # solo si lo necesitas desde el host
    environment:
      MONGO_INITDB_ROOT_USERNAME: tokyo
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_PASSWORD}
    volumes:
      - mongo_data:/data/db
    healthcheck:
      test: ["CMD", "mongosh", "--quiet", "--eval", "db.runCommand({ping:1}).ok"]
      interval: 10s
      timeout: 5s
      retries: 5

  api:
    build:
      context: ./api
    restart: unless-stopped
    depends_on:
      mongo:
        condition: service_healthy
    environment:
      DATABASE_URL: mongodb://tokyo:${MONGO_PASSWORD}@mongo:27017/app?authSource=admin
    ports:
      - "3000:3000"

volumes:
  mongo_data:
```

```sh
docker compose up -d
docker compose logs -f api
docker compose down            # sin -v: conserva volúmenes
docker compose up -d --build   # reconstruye tras cambios
```

## Dockerfile multi-stage (ejemplo TypeScript)

```dockerfile
FROM oven/bun:1 AS deps
WORKDIR /app
COPY package.json bun.lockb ./
RUN bun install --frozen-lockfile

FROM deps AS build
COPY . .
RUN bun run build

FROM oven/bun:1-slim AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/dist ./dist
COPY --from=build /app/node_modules ./node_modules
USER 1000
EXPOSE 3000
CMD ["bun", "dist/index.js"]
```

## Buenas prácticas

- Una imagen = un servicio; `restart: unless-stopped`
- Secretos por `.env` (nunca en la imagen) o `docker secret`
- `healthcheck` + `depends_on: condition: service_healthy`
- Etiquetas de versión exactas en producción (`mongo:7.0.14`, no `latest`)
- Límites si el host es pequeño: `mem_limit: 512m`, `cpus: 1.0`
- Logs con rotación:

```yaml
logging:
  driver: json-file
  options:
    max-size: "10m"
    max-file: "3"
```

Ver: [[16-SETUP-Y-SERVICIOS/03 - Reverse Proxy TLS y Dominios]]
