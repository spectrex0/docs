---
tags: [tokyo-blue/devstack, git, workflow]
created: 2026-12-10
---
# 27 — Git y flujo pro (para monorepos Bun)

> [!abstract] Git como herramienta de desarrollo, no solo de guardado
> Worktrees para trabajar en paralelo, rebase limpio, bisect para cazar
> regresiones y commits que explican el porqué.

## Ramas cortas + Conventional Commits
```bash
git switch -c feat/invoices-crud
git switch -c fix/login-rate-limit
git switch -c chore/deps-bun-update
```
Formato de mensaje (primer línea ≤72 chars, qué y por qué):
```
feat(invoices): paginacion por cursor en GET /invoices

El offset se degradaba pasada la pagina 50; cursor por (createdAt,id)
mantiene la query indexada en tenants grandes.
```
Tipos útiles: `feat`, `fix`, `chore`, `docs`, `test`, `refactor`, `perf`, `ci`.

## Worktrees: dos ramas a la vez sin stashear
```bash
git worktree add ../tokyo-app-fix -b fix/login-rate-limit
cd ../tokyo-app-fix && bun install   # cada worktree tiene su node_modules
git worktree list
# al terminar:
git worktree remove ../tokyo-app-fix
```
- En tu setup tmux/i3, cada worktree puede vivir en su ventana/panel: api en uno, web en otro.
- Ojo: dos dev servers del mismo puerto pelean — cambia `PORT` por worktree (`.env` local).

## Rebase interactivo (historias legibles antes del PR)
```bash
git rebase -i HEAD~4        # marca s squash / f fixup en los "wip"
git commit --fixup <sha>    # luego: git rebase -i --autosquash main
```
Regla: rebasea solo ramas *tuyas* sin pushear (o con `--force-with-lease`);
jamás reescribas historia pública compartida.

## Bisect: encontrar el commit que rompió algo en minutos
```bash
git bisect start
git bisect bad HEAD
git bisect good <sha-bueno-conocido>
# git corre tus tests en cada paso...
git bisect run bun test      # debe salir 0 si el commit está bien, !=0 si está mal
git bisect reset
```

## Buscar en la historia como un pro
```bash
git log --oneline -S "tokenHash" -- apps/api       # commits que tocaron ese string
git log --oneline -G "passwordHash"                 # regex en el diff
git blame src/index.ts | head                       # quién/cuándo escribió cada línea
git log --stat -3                                   # qué cambió en los últimos 3 commits
```

## Emergencias (sin pánico)
```bash
git revert HEAD              # deshace un commit público creando uno nuevo (seguro)
git revert --no-commit HEAD~1..HEAD   # preparar sin commitear (para ajustar luego)
git stash push -m "wip experimento" && git stash list && git stash pop
git cherry-pick <sha>        # trae UN commit puntual a tu rama
```
> [!warning] `reset --hard` es para ramas tuyas
> En `public/shared` usa `revert`. El reset borra historia que otros ya tienen.

## Limpieza de ramas mergeadas
```bash
git branch --merged main | grep -v '^\(main\|master\)$' | xargs -r git branch -d
```

## Plantilla de PR (`.github/pull_request_template.md`)
```md
## Qué cambia
<!-- 1-3 líneas: comportamiento nuevo, no lista de archivos -->

## Cómo probarlo
- [ ] `bunx tsc --noEmit`
- [ ] `bun test`
- [ ] Flujo manual: ...

## Riesgos / notas
- Migraciones/datos: ...
- Rollout detras de flag: sí/no
```

## `.gitignore` del stack (base sana)
```gitignore
node_modules/
.env
.env.*
!.env.example
dist/
uploads/
backups/
mongo-data/
*.log
coverage/
```

Siguiente → [28 - Integraciones y Webhooks](<28 - Integraciones y Webhooks.md>)
