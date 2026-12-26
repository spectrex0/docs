---
tags: [pentest, secretos, opsec, credenciales, higiene]
---

# Secrets Hygiene

Cómo manejar credenciales, tokens y evidencia sensible **sin filtrarlos** en notas, repos, historiales ni informes.

## Reglas fundamentales

1. **Nunca** pegues secretos reales en este vault ni en un repo git (aunque sea privado).
2. Usa siempre `REDACTED`, `<USER>`, `<PASSWORD>`, `<TOKEN>` en notas y reportes.
3. Si un secreto real se filtró a git: **rotarlo inmediatamente** — borrar el commit NO basta (queda en el historial y en forks/caches).
4. Separa **evidencia de trabajo** (local cifrada) de **notas navegables** (sin secretos).
5. Usa un gestor de contraseñas / `age` / `gpg` para guardar credenciales de laboratorio.

## Comandos útiles (y para qué sirven)

| Comando | Para qué sirve |
|---|---|
| `gitleaks detect --source . -v` | Escanea el árbol y el **historial git** en busca de claves/tokens filtrados |
| `trufflehog git file://. --only-verified` | Detecta secretos y verifica cuáles siguen activos |
| `git log -S 'API_KEY' --oneline` | Encuentra en qué commit apareció o desapareció una cadena concreta |
| `git filter-repo --replace-text replacements.txt` | Reescribe el historial para eliminar secretos (**después de rotarlos**) |
| `age -p -o secretos.age notas.txt` / `age -d secretos.age` | Cifra/descifra archivos con contraseña o clave pública |
| `gpg -c evidencia.txt` / `gpg -d evidencia.txt.gpg` | Cifrado simétrico estándar |
| `chmod 600 ~/.ssh/id_ed25519 ~/.aws/credentials ~/.netrc` | Permisos estrictos para archivos de credenciales |
| `shred -u -z archivo` / `rm -P` | Sobrescribe y borra un archivo temporal sensible (en SSD no garantiza borrado físico) |
| `history -c; unset HISTFILE` | Evita dejar comandos con contraseñas en el historial del shell |
| `HISTCONTROL=ignoredups:ignorespace` + ` comando` | El espacio inicial evita que el comando entre al historial |
| `env \| grep -iE 'key\|token\|pass'` | Revisa qué secretos hay expuestos en variables de entorno |
| `cat /proc/PID/environ \| tr '\0' '\n'` | Encuentra secretos en entorno de procesos (solo en auditoría autorizada) |

## Dónde se filtran secretos sin querer (y cómo revisar)

```bash
# Historiales de shell y de herramientas
grep -RiE 'pass|token|api[_-]?key|secret' ~/.bash_history ~/.zsh_history ~/.mysql_history ~/.psql_history 2>/dev/null

# Configs y dotfiles antes de subir dotfiles a GitHub
grep -RiE 'REDACTED|sk-[A-Za-z0-9]|ghp_|AKIA[0-9A-Z]{16}' ~/.config ~/.ssh ~/.aws ~/.gitconfig 2>/dev/null

# Antes de git push
gitleaks detect --source . -v
git diff --cached | grep -iE 'pass|token|key|secret'
```

## Manejo de credenciales durante un pentest

| Situación | Práctica correcta |
|---|---|
| Claves entregadas por el cliente | Guardarlas cifradas (`age`/`gpg`), nunca en notas markdown sincronizadas |
| Contraseñas crackeadas | Guardar en archivo local cifrado con acceso restringido (`600`), reportar solo `hash prefix + longitud` o `REDACTED` |
| Tokens de API / cloud | No imprimirlos en logs ni en capturas de pantalla; usar variables de entorno |
| Capturas de tráfico (`.pcap`) | Pueden contener credenciales en claro → cifrar y borrar al cerrar el engagement |
| Capturas de pantalla | Revisar que no muestren tokens, cookies ni datos personales antes de adjuntarlas |
| Entrega al cliente | Canal seguro acordado (portal cifrado / PGP), con hash SHA-256 del paquete |

## Si descubres una fuga

```text
1. ROTAR el secreto de inmediato (prioridad #1, antes que limpiar git)
2. Revocar sesiones/tokens relacionados y revisar logs de uso indebido
3. Eliminar el secreto del working tree Y del historial (git filter-repo / BFG)
4. Force-push coordinado con el equipo + avisar a quienes hicieron clone/fork
5. Añadir pre-commit hook (gitleaks / detect-secrets) y documentar el incidente
```

Ver [[00-INDEX/SCOPE-Y-AUTORIZACION|Scope y Autorización]], [[06-POST-EXPLOITATION/Cleanup and Remediation|Cleanup and Remediation]] y [[13-REPORTING/Evidence Handling|Evidence Handling]].
