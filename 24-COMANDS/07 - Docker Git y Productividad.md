---
tags: [docker, git, tmux, vim, productividad, comandos]
---

# 07 - Docker Git y Productividad

Docker/Podman, Git avanzado, tmux, vim, compresión y utilidades diarias.

## Docker: imágenes, contenedores, volúmenes

```sh
sudo systemctl enable --now docker
sudo usermod -aG docker $USER        # requiere cerrar sesión

docker version; docker info
docker images; docker image ls
docker pull alpine:latest
docker run -it --rm alpine sh
docker run -d --name web -p 8080:80 nginx:alpine
docker run -it --rm --network host --cap-add=NET_ADMIN kali-linux:latest
docker run -it --rm -v "$PWD:/work" -w /work python:3.12-slim bash
docker ps; docker ps -a
docker logs -f --tail 50 web
docker exec -it web sh
docker exec -u root web apt update
docker cp archivo web:/tmp/
docker cp web:/tmp/archivo ./
docker stop web; docker start web; docker restart web
docker kill web; docker rm -f web
docker rmi imagen; docker image prune -a
docker commit web mi-imagen:tag
docker inspect web | jq '.[0].NetworkSettings'
docker stats
docker top web
docker port web
docker diff web
docker export web > web.tar; docker import web.tar mi-imagen
docker save mi-imagen -o imagen.tar; docker load -i imagen.tar
```

## Docker Compose y redes

```sh
docker compose up -d --build
docker compose ps
docker compose logs -f --tail=100
docker compose down
docker compose down -v               # borra volúmenes (¡cuidado!)
docker compose exec service sh
docker compose run --rm service comando
docker compose config
docker compose pull && docker compose up -d

docker network ls
docker network create lab-net
docker network inspect lab-net
docker network connect lab-net web
docker volume ls
docker volume prune
docker system df
docker system prune -af --volumes    # limpieza total
```

Ejemplo `compose.yaml` de laboratorio aislado:

```yaml
services:
  target:
    image: alpine:3.20
    command: sh -c "apk add --no-cache openssh-server && ssh-keygen -A && adduser -D lab && echo 'lab:REDACTED' | chpasswd && /usr/sbin/sshd -D"
    ports:
      - "2222:22"
    networks: [lab]
networks:
  lab:
    internal: true
```

## Podman (sin daemon root)

```sh
podman run -it --rm alpine sh
podman ps -a
podman generate systemd --name contenedor --files
podman compose up -d
```

## Git: uso diario y avanzado

```sh
git status -sb
git log --oneline --graph --decorate --all -20
git diff; git diff --staged; git diff HEAD~1
git add -p                           # añadir por hunks
git commit -m 'feat: ...'
git commit --amend --no-edit
git restore archivo; git restore --staged archivo
git reset --soft HEAD~1; git reset --hard HEAD~1
git stash push -m 'wip'; git stash pop; git stash list; git stash clear

# Ramas
git switch -c rama; git switch main
git branch -a; git branch -d rama; git branch -D rama
git merge --no-ff rama
git rebase -i HEAD~5
git cherry-pick COMMIT
git revert COMMIT

# Remotos
git remote -v
git fetch --all --prune
git pull --rebase
git push -u origin rama
git push --force-with-lease

# Inspección
git show COMMIT --stat
git blame archivo
git log -S 'palabra' --oneline       # cuándo se añadió/quitó
git log --follow -- archivo
git bisect start; git bisect bad; git bisect good TAG; git bisect run ./test.sh
git grep 'patrón'
git ls-files | grep '\.env$'
git clean -nd; git clean -fd

# Configuración y secretos
git config --global user.name 'Nombre'
git config --global user.email 'correo'
git config --global core.editor vim
git config --global init.defaultBranch main
gitleaks detect --source . -v         # buscar secretos antes de pushear
trufflehog git file://. --only-verified
```

## tmux (sesiones que sobreviven al SSH)

```sh
tmux new -s lab
tmux new-session -d -s scan 'nmap -sV TARGET'
tmux ls
tmux attach -t lab
tmux kill-session -t lab
tmux kill-server
# Dentro: Ctrl+B then C (nueva ventana), % (split vertical), " (horizontal),
#         arrows (mover), D (detach), [ (scroll / copiar), P (paste),
#         Ctrl+B ? (ayuda)
```

## Vim / Neovim mínimo

```vim
:w / :q / :wq / :q! / :x
i / a / o / v / V / Ctrl+v
dd / yy / p / u / Ctrl+r
/patrón  n  N
:%s/foo/bar/g
:%s/foo/bar/gc
:set number / :set paste
:earlier 5m / :later 5m
:!ls
```

## SSH y dotfiles

```sh
ssh-keygen -t ed25519 -C 'lab'
ssh-add ~/.ssh/id_ed25519; ssh-add -l
cat ~/.ssh/config
chmod 700 ~/.ssh; chmod 600 ~/.ssh/id_ed25519 ~/.ssh/config
# Copiar dotfiles a otra máquina
rsync -av ~/.zshrc ~/.vimrc ~/.gitconfig USER@HOST:~/
```

## Compresión, cifrado y transferencias

```sh
tar -czf salida.tar.gz dir/
zip -e -r salida.zip dir/            # cifrado con contraseña
7z a -p salida.7z dir/
gpg -c archivo                       # cifrado simétrico
gpg -o salida.gpg -e -r REDACTED archivo
openssl enc -aes-256-cbc -salt -pbkdf2 -in archivo -out archivo.enc
openssl enc -d -aes-256-cbc -pbkdf2 -in archivo.enc -out archivo
sha256sum -c SUMS.txt
python3 -m http.server 8000
python3 -m ftptool? (no) → pip install pyftpdlib && python3 -m pyftpdlib -p 21
```

## Utilidades de productividad

```sh
# plantillas y snippets
printf '%s\n' '#!/usr/bin/env bash' 'set -euo pipefail' > script.sh && chmod +x script.sh
# ver diffs de carpetas
diff -rq dirA dirB
# árbol sin binarios
tree -L 3 -I '.git|node_modules|__pycache__'
# repetir comando cada 5s
watch -n 5 'date; ss -tulpn | head'
# temporizador
sleep 300; notify-send 'Listo'
# captura de pantalla (X11/Wayland)
import -window root /tmp/shot.png
scrot /tmp/shot.png
grim /tmp/shot.png
# conversión / recorte de imágenes
convert img.png -resize 50% img-small.png
ffmpeg -i video.mp4 -vn -acodec libmp3lame salida.mp3
# PDF / texto
pdftotext archivo.pdf -
pdfinfo archivo.pdf
```

## ¿Para qué sirve cada comando?

### Docker y Podman

| Comando / flag | Para qué sirve | Detalle |
|---|---|---|
| `systemctl enable --now docker` | Arranca Docker y lo activa en el boot | `--now` = enable + start |
| `usermod -aG docker $USER` | Permite usar Docker sin `sudo` | ⚠️ En la práctica **equivale a root** (montar `/` del host) |
| `docker version` / `docker info` | Versión cliente/servidor / configuración completa (storage, runtime, registros) | Diagnóstico |
| `docker pull alpine:latest` | Descarga una imagen desde el registro | Especificar tag fijo (`alpine:3.20`) para reproducibilidad |
| `docker run -it --rm alpine sh` | Crea y entra a un contenedor efímero (`--rm` lo borra al salir) | `-it` = interactivo + TTY |
| `docker run -d --name web -p 8080:80 nginx` | Levanta en background (`-d`) y publica el puerto 80 en `localhost:8080` | `-p HOST:CONTENEDOR` |
| `docker run --network host --cap-add=NET_ADMIN` | Usa la red del host y añade capacidad de administración de red | Para laboratorios de red / sniffing |
| `docker run -v "$PWD:/work" -w /work IMAGE bash` | Monta el directorio actual en `/work` y lo fija como cwd | Compilar sin copiar archivos a la imagen |
| `docker ps` / `docker ps -a` | Contenedores en ejecución / todos (incluidos parados) | Ver estado y puertos |
| `docker logs -f --tail 50 web` | Muestra los últimos 50 logs y sigue en vivo | Depurar arranque fallido |
| `docker exec -it web sh` / `-u root` | Abre shell dentro de un contenedor en ejecución | `-u root` entra como root aunque el entrypoint use otro usuario |
| `docker cp archivo web:/tmp/` / `docker cp web:/tmp/archivo ./` | Copia archivos dentro / fuera del contenedor | Extraer evidencia de un lab |
| `docker stop` / `start` / `restart` / `kill` / `rm -f` | Detiene con gracia / arranca / reinicia / mata / borra | `rm -f` fuerza parada+eliminación |
| `docker rmi` / `image prune -a` | Borra una imagen / todas las imágenes no usadas | `prune -a` incluye etiquetadas sin contenedor |
| `docker commit web mi-imagen:tag` | Guarda el estado actual de un contenedor como nueva imagen | Congelar un lab vulnerable |
| `docker inspect` / `stats` / `top` / `port` | JSON completo / consumo en vivo / procesos / mapeo de puertos | `inspect \| jq '.[0].NetworkSettings'` |
| `docker diff web` | Archivos añadidos/cambiados/borrados respecto a la imagen | Ver qué modificó un exploit en el lab |
| `docker export` / `import` / `save` / `load` | Exporta filesystem / importa como imagen / guarda imagen con capas / carga | `save` conserva historial; `export` solo el FS |
| `docker compose up -d --build` / `down` / `down -v` | Levanta servicios del YAML en background reconstruyendo / baja / baja **y borra volúmenes** | `-v` destruye datos |
| `docker compose ps` / `logs -f` / `config` | Estado / logs / valida y muestra el YAML resuelto | `exec` y `run --rm` para entrar o ejecutar un one-shot |
| `docker network create --internal lab-net` | Red aislada **sin acceso a Internet** | Ideal para explotar servicios sin riesgo |
| `docker system df` / `system prune -af --volumes` | Uso de disco / limpieza total (imágenes, contenedores, redes, volúmenes) | ⚠️ Borra todo lo no activo |
| `podman run` / `generate systemd` | Docker sin daemon ni root / genera unit systemd para el contenedor | Rootless por defecto |

### Git

| Comando | Para qué sirve | Detalle |
|---|---|---|
| `git status -sb` | Estado + rama actual en una línea | `??` sin seguimiento, `M` modificado, `A` añadido |
| `git log --oneline --graph --decorate --all` | Historial ramificado compacto con tags y ramas | Ver la topología del repo |
| `git diff` / `git diff --staged` | Cambios sin preparar / cambios ya en el índice | Revisar antes de `commit` |
| `git add -p` | Añade cambios **por fragmentos** interactivamente | Evita meter secretos o cambios accidentales |
| `git commit --amend --no-edit` | Corrige el último commit sin cambiar el mensaje | Solo si aún no lo pusiste a remoto |
| `git restore` / `git restore --staged` | Descarta cambios en el working tree / saca del índice | Alternativa moderna a `git checkout --` |
| `git reset --soft HEAD~1` / `--hard HEAD~1` | Deshace el commit conservando cambios / **borra** cambios | `--hard` es destructivo |
| `git stash push -m 'wip'` / `pop` / `list` | Guarda trabajo sin commitear / recupera / lista | Cambiar de rama rápido |
| `git switch -c rama` / `git switch main` | Crea y cambia a rama / vuelve a main | Moderno frente a `git checkout -b` |
| `git merge --no-ff` / `git rebase -i HEAD~5` | Une conservando un commit de merge / reescribe los últimos 5 commits | `rebase -i` para limpiar `pick`/`squash`/`fixup` |
| `git cherry-pick COMMIT` / `git revert COMMIT` | Aplica un commit de otra rama / crea un commit inverso | `revert` es seguro en historial público |
| `git fetch --all --prune` / `git pull --rebase` | Baja refs y borra ramas locales de remotos eliminados / actualiza rebasando | `--prune` limpia ramas fantasma |
| `git push --force-with-lease` | Fuerza push **solo** si el remoto no cambió desde tu fetch | Más seguro que `--force` |
| `git show COMMIT --stat` / `git blame` | Diff y archivos de un commit / autor y línea de cada línea | Saber quién tocó qué y cuándo |
| `git log -S 'palabra'` / `--follow -- archivo` | Cuándo se añadió/quitó una cadena / historial renombrando archivo | Encontrar introducción de secretos o bugs |
| `git bisect start/bad/good/run` | Búsqueda binaria del commit que introdujo un bug | Automatiza con un script de test |
| `git grep` / `git clean -nd` / `-fd` | Busca en archivos versionados / previsualiza / borra sin seguimiento | `-nd` = dry-run antes de `-fd` |
| `gitleaks detect --source . -v` / `trufflehog` | Escanea el historial en busca de credenciales filtradas | **Antes de pushear** o al auditar un repo |

### tmux, vim, SSH y utilidades

| Comando | Para qué sirve | Detalle |
|---|---|---|
| `tmux new -s lab` / `ls` / `attach -t lab` | Crea sesión con nombre / lista / se reconecta | Las sesiones sobreviven a desconexiones SSH |
| `tmux new-session -d -s scan 'nmap ...'` | Lanza un comando en sesión separada (`-d` detached) | Escaneos largos sin bloquear tu terminal |
| `Ctrl+B` + `C` / `%` / `"` / `D` / `[` | Nueva ventana / split vertical / horizontal / detach / scroll | Atajos base de tmux |
| `ssh-keygen -t ed25519 -C 'lab'` / `ssh-copy-id` | Genera par de claves / instala la pública en el servidor | Ed25519: recomendada actualmente |
| `ssh-add -l` / `chmod 700 ~/.ssh; chmod 600 ~/.ssh/config` | Lista claves cargadas / fija permisos estrictos | SSH rechaza permisos demasiado abiertos |
| `gpg -c archivo` / `openssl enc -aes-256-cbc -salt -pbkdf2` | Cifrado simétrico con contraseña / AES-256 con derivación PBKDF2 | Proteger evidencia o credenciales en tránsito |
| `sha256sum -c SUMS.txt` | Verifica integridad de archivos contra su suma | Validar descargas y evidencia |
| `diff -rq dirA dirB` | Compara dos carpetas indicando solo qué difiere | Auditar copias |
| `tree -L 3 -I '.git\|node_modules'` | Árbol visual excluyendo carpetas ruidosas | Entender un repo rápido |
| `watch -n 5` / `sleep 300; notify-send` | Repite cada 5 s / aviso tras temporizador | Monitoreo y recordatorios |
| `import -window root` / `scrot` / `grim` | Captura de pantalla en X11 / X11 / Wayland | Documentar evidencia visual |
| `convert img.png -resize 50%` / `ffmpeg -i video.mp4 ...` | Redimensiona imagen / extrae audio MP3 | Procesar capturas y evidencia |
| `pdftotext` / `pdfinfo` | Extrae texto / metadatos de un PDF | Leer documentación o informes |

Ver [[24-COMANDS/03 - Bash Zsh y One-Liners|One-Liners]] y [[24-COMANDS/01 - Kali Linux Esencial|Kali Linux Esencial]].
