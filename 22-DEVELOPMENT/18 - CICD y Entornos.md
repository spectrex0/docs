---
tags: [tokyo-blue/devstack, cicd, devops]
created: 2026-12-10
---
# 18 — CI/CD y entornos

> [!abstract] Base en [10 - Despliegue y DevOps](<10 - Despliegue y DevOps.md>); calidad local en [25 - Testing Avanzado y Calidad](<25 - Testing Avanzado y Calidad.md>)
> Aquí: pipeline serio con caché, filtros por ruta, publicación de imagen
> a GHCR, entornos separados y rollback sin sudar.

## Pipeline que sí ahorra minutos (GitHub Actions)
```yaml
# .github/workflows/ci.yml
name: CI
on:
  push: { branches: [main] }
  pull_request:
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true          # pushes nuevos cancelan lo viejo
jobs:
  check:
    runs-on: ubuntu-latest
    services:
      mongo:
        image: mongo:7
        ports: ["27017:27017"]
        env: { MONGO_INITDB_ROOT_USERNAME: tokyo, MONGO_INITDB_ROOT_PASSWORD: tokyo123 }
    env:
      DATABASE_URL: mongodb://tokyo:tokyo123@localhost:27017/tokyo-app-test?authSource=admin
      JWT_SECRET: ci-secret-de-prueba-32-caracteres-ok
    steps:
      - uses: actions/checkout@v4
      - uses: oven-sh/setup-bun@v2
      - uses: actions/cache@v4
        with:
          path: ~/.bun/install/cache
          key: bun-${{ hashFiles('bun.lockb') }}
      - run: bun install --frozen-lockfile
      - run: bunx prisma db push --schema apps/api/prisma/schema.prisma
      - run: bunx tsc --noEmit
      - run: bun test
```

## Filtros por ruta (no correr todo por un typo en docs)
```yaml
on:
  push:
    paths: ["apps/**", "packages/**", "package.json", "bun.lockb", ".github/workflows/ci.yml"]
  pull_request:
    paths: ["apps/**", "packages/**", "package.json", "bun.lockb", ".github/workflows/ci.yml"]
```
Un cambio solo en `obsidian-vault/` o en el README no debe pagar CI entero.

## Publicar imagen a GHCR al mergear a main
```yaml
  docker:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: check
    runs-on: ubuntu-latest
    permissions: { contents: read, packages: write }
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: "${{ github.actor }}"
          password: "${{ secrets.GITHUB_TOKEN }}"
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: "ghcr.io/${{ github.repository }}-api:latest"
```
En el servidor: `docker compose pull api && docker compose up -d api` (con el
`image:` apuntando a GHCR) y listo el deploy.

## Entornos sin mezclar datos (la regla de oro)
| Entorno | Base de datos | Secretos |
|---|---|---|
| dev (local) | Mongo Docker `tokyo-app` | `.env` local con valores de juguete |
| CI | Mongo efímero de servicio `tokyo-app-test` | secrets del workflow, desechables |
| prod | Atlas o Mongo del VPS | **Secrets del host** (o GitHub Environments con protection rules) |

- Cada entorno con su `DATABASE_URL` y su `JWT_SECRET`: jamás compartidos.
- `prisma db push` en prod = paso manual/aprobado, nunca automático tras un push a main sin revisión.
- GitHub Environments: crea `production` con aprobación requerida para proteger el deploy.

## Rollback en 30 segundos (las dos formas honestas)
1. **Imagen anterior:** redeploya el tag anterior de GHCR (`:previous`) — conserva el tag bueno anterior al actualizar `latest` (ej. también tagea con el SHA).
2. **Azul/verde casero:** dos compose projects (`api-blue` :3001, `api-green` :3002); Caddy apunta a una; al deployar, levantas la otra, verificas `/ready` ([19 - Observabilidad y Operaciones](<19 - Observabilidad y Operaciones.md>)) y cambias el `reverse_proxy`. Si algo huele mal, regresas el Caddyfile.

## Deploy del front (simple y gratis)
- Cloudflare Pages/Vercel conectados al repo: cada push a `main` = build de `apps/web`.
- Previews por PR automáticos en ambas plataformas (URL temporal por PR) — oro para revisar UI sin tocar prod.
- La API que consume ese preview debe permitir ese origen en CORS (o usa el proxy de Vite solo en dev).

Siguiente → [19 - Observabilidad y Operaciones](<19 - Observabilidad y Operaciones.md>)
