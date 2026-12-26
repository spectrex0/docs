---
tags: [bash, zsh, shell, one-liners, comandos, linux]
---

# 03 - Bash Zsh y One-Liners

Utilidades de shell para exprimir Bash/Zsh en cualquier distro (Kali, Arch, Debian, RHEL). Muchas funcionan igual en macOS salvo ` GNU coreutils`.

## Navegación y shell

```sh
cd -                                 # volver al directorio anterior
pushd /ruta && popd                  # pila de directorios
mkdir -p a/b/c
ls -lahtr                            # ordenado por fecha, invertido
tree -L 2 -a
pwd -P                               # ruta física sin symlinks
!comando                             # repetir último comando
!!                                   # último comando
!$                                   # último argumento del comando anterior
^old^new                             # sustituir en comando anterior
Ctrl+R                               # búsqueda inversa en historial
Alt+.                                # insertar último argumento
shopt -s histappend                  # no sobrescribir historial
export HISTSIZE=10000 HISTFILESIZE=20000 HISTCONTROL=ignoredups:ignorespace
fc -l 1 | tail -20                   # listar historial con números
```

## find: localizar archivos y chmod masivo

```sh
find . -name '*.log'
find / -iname '*flag*' -type f 2>/dev/null
find . -type f -size +100M -exec ls -lh {} \;
find . -type f -empty -delete
find . -type d -empty -delete
find . -type f -mmin -60             # modificados en la última hora
find . -type f -mtime +30            # con más de 30 días
find . -type f -newer referencia.txt
find / -perm -4000 -type f 2>/dev/null       # SUID
find / -perm -2000 -type f 2>/dev/null       # SGID
find / -perm -u=s -type f 2>/dev/null
find / -type f -writable 2>/dev/null         # escribibles por todos
find . -type l -xtype l                      # symlinks rotos
find . -type f -name '*.sh' -exec chmod +x {} +
find . -type f -name '*.txt' -print0 | xargs -0 grep -i 'palabra'
find / -name 'id_rsa*' -o -name '*.pem' 2>/dev/null
find / -name '.env' -o -name 'wp-config.php' 2>/dev/null
```

## grep / ripgrep / ag

```sh
grep -RnI 'patrón' /ruta/ 2>/dev/null        # recursivo, con línea, sin binarios
grep -rniE 'pass|secret|token|api[_-]?key' /var/www/ 2>/dev/null
grep -v '^#' archivo | grep -v '^$'          # sin comentarios ni líneas vacías
grep -oE '[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-z]{2,}' archivo | sort -u
grep -c 'error' /var/log/syslog
grep -q 'ok' archivo && echo "encontrado"
grep -A3 -B3 'ERROR' log
grep -Fxf allowed.txt candidate.txt          # intersección de archivos
grep -Fxvf allowed.txt candidate.txt         # diferencia
rg -n --hidden -g '!.git' 'API_KEY' .
rg -l 'patrón' . | xargs sed -i 's/REDACTED/NUEVO/g'
```

## sed: edición de flujo

```sh
sed 's/foo/bar/' archivo                     # primera aparición por línea
sed 's/foo/bar/g' archivo                    # todas
sed -i 's/foo/bar/g' archivo                 # in-place (GNU)
sed -i.bak 's/foo/bar/g' archivo             # con backup
sed -n '10,20p' archivo                      # imprimir rango
sed -n '/START/,/END/p' archivo
sed '1d' archivo                             # borrar primera línea
sed '/^#/d;/^$/d' archivo
sed '$a\NUEVA LINEA' archivo
sed 's/.*\(palabra\).*/\1/' archivo
sed 's/^/PREFIJO /' archivo
```

## awk: procesamiento de columnas

```sh
awk '{print $1}' archivo                     # primera columna
awk -F: '{print $1, $7}' /etc/passwd         # user + shell
awk -F: '$7=="/bin/bash" {print $1}' /etc/passwd
awk '$3 > 100 {print}' datos.txt
awk '{sum+=$1} END {print sum}' numeros.txt  # suma
awk '{a[$1]++} END {for (k in a) print a[k], k}' log | sort -rn | head
awk 'NR==1 || /ERROR/' log
awk '{print $0 > ("salida_" $1 ".txt")}' datos.txt
awk 'BEGIN {for(i=65;i<=90;i++) printf "%c", i; print ""}'
```

## Ordenar, deduplicar, cortar, pegar

```sh
sort archivo | uniq -c | sort -rn | head -20 # top 20 líneas repetidas
sort -u archivo
cut -d: -f1,3 /etc/passwd
paste -d',' archivo1 archivo2
comm -23 <(sort a.txt) <(sort b.txt)         # solo en a
comm -12 <(sort a.txt) <(sort b.txt)         # intersección
diff -u a.txt b.txt
wc -l -w -c archivo
head -n 20 archivo; tail -n 20 -f archivo
nl -ba archivo | sed -n '40,60p'
shuf archivo | head -10
seq 1 100
```

## xargs y paralelismo

```sh
cat hosts.txt | xargs -P 10 -I{} sh -c 'ping -c1 -W1 {} >/dev/null && echo UP {}'
find . -name '*.log' -print0 | xargs -0 -P 4 gzip
cat urls.txt | xargs -n1 -P 8 curl -s -o /dev/null -w '%{http_code} %{url_effective}\n'
parallel -j 20 'nmap -sn {}' ::: $(cat hosts.txt)   # GNU parallel
```

## curl y wget

```sh
curl -i http://TARGET/
curl -IL --compressed http://TARGET/
curl -s -A 'Mozilla/5.0' -b cookies.txt -c cookies.txt -L http://TARGET/
curl -X POST -d 'user=admin&pass=REDACTED' http://TARGET/login
curl -H 'Content-Type: application/json' -d '{"key":"val"}' http://TARGET/api
curl -H 'Authorization: Bearer REDACTED' http://TARGET/api
curl --upload-file archivo http://TARGET/upload
curl -o salida.bin http://TARGET/archivo
curl -s http://TARGET/ | jq '.data[] | .name'
curl --resolve HOST:443:TARGET_IP https://HOST/   # forzar IP de un vhost
curl -k --http1.1 --path-as-is 'http://TARGET/../../etc/passwd'
curl -w 'HTTP:%{http_code} SIZE:%{size_download} TIME:%{time_total}\n' -o /dev/null -s URL
wget -c --timeout=10 --tries=3 -O salida URL
wget -r -np -nH --cut-dirs=1 http://TARGET/dir/    # mirror de directorio
```

## jq (JSON)

```sh
jq '.' archivo.json
jq '.items[] | {id, name}' archivo.json
jq -r '.token' response.json
jq '.. | objects | select(has("password"))' big.json   # buscar claves
jq -r '.[] | [.a,.b] | @csv' data.json
echo '{"a":1}' | jq '.a += 2'
jq -s '.[0] * .[1]' a.json b.json                       # merge
```

## Python one-liners útiles

```sh
python3 -m http.server 8000 --bind 0.0.0.0
python3 -m json.tool archivo.json
python3 -c "import os; print(os.urandom(32).hex())"
python3 -c "import base64; print(base64.b64encode(b'texto').decode())"
python3 -c "import base64; print(base64.b64decode('dGV4dG8=').decode())"
python3 -c "import hashlib; print(hashlib.sha256(b'texto').hexdigest())"
python3 -c "from urllib.parse import quote; print(quote('a b&c'))"
python3 -c "import socket; s=socket.create_connection(('TARGET',80),2); s.sendall(b'GET / HTTP/1.0\r\n\r\n'); print(s.recv(4096).decode())"
python3 -c "import pty; pty.spawn('/bin/bash')"          # TTY aproximada
python3 -m pipreqs . --force                             # generar requirements.txt
```

## Codificación, hashes y randomness

```sh
base64 <<< 'texto'
echo 'dGV4dG8=' | base64 -d
printf 'texto' | base32; echo 'ORSXG5A=' | base32 -d
printf 'texto' | xxd -p; echo '746578746f' | xxd -r -p
printf 'texto' | od -An -tx1
urlencode() { python3 -c "import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1]))" "$1"; }
urldecode() { python3 -c "import urllib.parse,sys; print(urllib.parse.unquote(sys.argv[1]))" "$1"; }
md5sum archivo; sha1sum archivo; sha256sum archivo; sha512sum archivo
echo -n 'texto' | sha256sum
openssl rand -hex 16
openssl rand -base64 32
openssl passwd -6 -salt salt123 'REDACTED'              # hash SHA-512 crypt
cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 16 | head -5
date +%s; date -d @1700000000; date -u +'%Y-%m-%dT%H:%M:%SZ'
```

## Compresión y archivos

```sh
tar -czf salida.tar.gz /ruta/
tar -xzf salida.tar.gz -C /destino/
tar -tf salida.tar.gz
tar --exclude='*.log' -czf salida.tgz /ruta/
zip -r salida.zip carpeta/
unzip salida.zip -d /destino/
7z a salida.7z carpeta/
7z x salida.7z
gzip -k archivo; gunzip archivo.gz
zcat archivo.gz | grep 'ERROR'
split -b 10M archivo.bin parte_
cat parte_* > archivo.bin
sha256sum archivo.bin
file archivo; strings archivo | head -40; binwalk archivo
```

## Procesos, señales y rendimiento

```sh
ps auxf
ps -eo pid,ppid,user,%cpu,%mem,cmd --sort=-%cpu | head -15
top; htop; btop
pgrep -af 'nmap|python'
kill PID; kill -9 PID; pkill -f 'nombre'
killall -HUP sshd
nice -n 10 comando; renice -n -5 -p PID
nohup comando > salida.log 2>&1 &
disown
watch -n 1 'ss -tulpn'
time comando
/usr/bin/time -v comando
pmap -x PID
cat /proc/PID/cmdline | tr '\0' ' '; echo
cat /proc/PID/environ | tr '\0' '\n'
```

## Variables,Expansiones y trucos

```sh
: "${VAR:=valor_por_defecto}"        # asignar si vacía
echo "${VAR:-fallback}"              # usar fallback si vacía
echo "${VAR##*/}"                    # basename
echo "${VAR%.*}"                     # sin extensión
echo "${VAR//foo/bar}"               # reemplazar todos
for i in {1..254}; do ping -c1 -W1 192.168.1.$i >/dev/null && echo "UP 192.168.1.$i"; done
for f in *.log; do echo "== $f =="; wc -l "$f"; done
while IFS= read -r line; do echo "[$line]"; done < archivo
[[ -f archivo ]] && echo existe
[[ -z "$VAR" ]] && echo vacía
{ comando1; comando2; } > salida.txt 2>&1
comando1 | tee salida.log
diff <(sort a) <(sort b)
mktemp; mktemp -d
trap 'rm -rf "$TMPDIR"' EXIT
```

## Zsh: ayudas rápidas

```sh
autoload -Uz compinit && compinit
setopt EXTENDED_GLOB
# **/*.log             recursivo
# ^*.txt               todo salvo .txt
# (*.py|*.sh)          alternancia
# zstyle ':completion:*' menu select
# plugins=(git docker systemctl nmap) en ~/.zshrc (oh-my-zsh)
bindkey -e                          # modo teclas Emacs
```

## ¿Para qué sirve cada comando?

### Shell, navegación e historial

| Comando / sintaxis | Para qué sirve | Detalle |
|---|---|---|
| `cd -` | Vuelve al directorio anterior | Alterna entre dos carpetas rápidamente |
| `pushd / popd` | Apila directorios y vuelve al anterior | Navegación por varios sitios sin perder el rastro |
| `mkdir -p a/b/c` | Crea carpetas anidadas sin error si ya existen | `-p` = parents |
| `ls -lahtr` | Lista todo (`-a`), detallado (`-l`), legible (`-h`), ordenado por fecha (`-t`) invertido (`-r`) | Ver los archivos más recientes al final |
| `pwd -P` | Ruta física real resolviendo symlinks | Diferenciar un enlace de su destino |
| `!!` / `!comando` / `!$` | Repite el último comando / el último que empieza por `comando` / inserta el último argumento | Atajos de historial |
| `^old^new` | Repite el comando anterior sustituyendo `old` por `new` | Corregir un typo rápido |
| `Ctrl+R` | Búsqueda inversa interactiva en el historial | Recuperar comandos largos |
| `Alt+.` | Inserta el último argumento del comando anterior | Ahorra reescribir rutas |
| `shopt -s histappend` | Añade al historial en vez de sobrescribirlo al cerrar shells | No perder historial con varias terminales |
| `HISTCONTROL=ignoredups:ignorespace` | No guarda duplicados ni comandos que empiezan con espacio | **Truco OPSEC:** ` comando` no deja rastro en historial |
| `fc -l 1` | Lista el historial numerado | Con `fc 10 20` abre esas líneas en el editor |

### `find` y búsqueda de archivos

| Opción | Para qué sirve | Ejemplo de uso |
|---|---|---|
| `-name` / `-iname` | Nombre exacto / sin distinguir mayúsculas | Buscar `*.log`, `*flag*` |
| `-type f` / `-type d` / `-type l` | Solo archivos / carpetas / symlinks | Evitar ruido en búsquedas |
| `-size +100M` / `-empty` | Mayor de 100 MB / vacío | Localizar consumo de disco o huecos |
| `-mmin -60` / `-mtime +30` / `-newer ref` | Modificado en última hora / hace más de 30 días / más reciente que `ref` | **Forense:** encontrar lo tocado durante un incidente |
| `-perm -4000` / `-perm -2000` / `-perm -o=w` | Con bit SUID / SGID / escribible por otros | [[07-PRIVESC-LINUX/SUID SGID Capabilities\|PrivEsc Linux]] |
| `-writable` | Escribible por el usuario actual | Identificar targets de escalada |
| `-xtype l` | Symlinks rotos (apuntan a archivo inexistente) | Limpieza |
| `-exec cmd {} +` | Ejecuta `cmd` sobre todos los resultados de una vez (más rápido que `\;`) | `chmod +x`, `ls -la` masivo |
| `-print0 \| xargs -0` | Separa por NUL para soportar espacios/saltos en nombres | **Siempre** que pipes a `xargs` con rutas |
| `2>/dev/null` | Silencia errores de `Permission denied` | Barrer `/` sin ruido |

### `grep` / `rg`, `sed`, `awk` y procesamiento de texto

| Comando / flag | Para qué sirve | Detalle |
|---|---|---|
| `grep -R` / `-n` / `-I` | Recursivo / con número de línea / ignora binarios | `-RnI` es el estándar para buscar en código o logs |
| `grep -iE` | Sin distinguir mayúsculas (`-i`) + regex extendida (`-E`) | `pass\|secret\|token` |
| `grep -v` | Invierte: líneas que **no** coinciden | Quitar comentarios `grep -v '^#'` |
| `grep -c` / `-q` | Cuenta coincidencias / modo silencioso (solo exit code) | `-q` para `&& echo encontrado` en scripts |
| `grep -A3 -B3` | Muestra 3 líneas después / antes | Contexto de un error en logs |
| `grep -oE 'regex'` | Imprime **solo** la parte coincidente | Extraer emails, IPs, tokens |
| `grep -Fxf a b` / `-Fxvf` | Intersección / diferencia exacta de líneas entre archivos | Comparar listas de usuarios o dominios |
| `rg -n --hidden -g '!.git'` | Ripgrep: como grep pero mucho más rápido, respeta `.gitignore` | `-g '!.git'` incluye carpetas ocultas |
| `sed 's/foo/bar/g'` | Sustituye todas las apariciones por línea | Sin `-i` solo imprime; con `-i.bak` edita y guarda backup |
| `sed -n '10,20p'` / `/START/,/END/p` | Imprime un rango de líneas / entre dos patrones | Extraer bloques de config |
| `sed '/^#/d;/^$/d'` | Borra comentarios y líneas vacías | Limpiar configs |
| `awk '{print $1}'` | Imprime la columna 1 (delimitada por espacio) | `-F:` cambia delimitador (para `/etc/passwd`) |
| `awk '$3 > 100'` | Filtra por condición numérica | Seleccionar UID > 100, puertos, tamaños |
| `awk '{sum+=$1} END {print sum}'` | Suma una columna | Totalizar bytes, tiempos |
| `awk '{a[$1]++} END {for(k in a) print a[k],k}'` | Cuenta frecuencias por clave | Top IPs, errores, usuarios |
| `sort -u` / `sort \| uniq -c \| sort -rn` | Únicos / contar y ordenar descendente | Top 20 líneas repetidas |
| `cut -d: -f1,3` | Extrae campos por delimitador | Usuarios y UID de `/etc/passwd` |
| `paste -d',' a b` | Une líneas de dos archivos con coma | Combinar columnas |
| `comm -23` / `-12` | Solo en A / intersección (archivos **ordenados**) | Comparar wordlists |
| `diff -u a b` | Diferencias en formato unificado | Parchear o revisar cambios |
| `wc -l -w -c` | Líneas, palabras, bytes | Medir wordlists y logs |
| `shuf` / `seq 1 100` | Mezcla aleatoria / genera secuencia | Bucles y pruebas |
| `xargs -P 10 -I{}` | Ejecuta en paralelo (10 procesos) sustituyendo `{}` | Escaneo o ping masivo |
| `parallel -j 20` | GNU parallel: paralelismo más robusto con progreso y reintentos | Mismo uso con `:::` |

### `curl`, `jq` y Python one-liners

| Comando / flag | Para qué sirve | Detalle |
|---|---|---|
| `curl -i` / `-I` | Incluye headers (`-i`) / **solo** headers HEAD (`-I`) | Ver `Server:`, `Set-Cookie`, redirecciones |
| `curl -L` / `--compressed` | Sigue redirecciones / pide compresión | Navegar como un browser |
| `curl -A 'Mozilla/5.0'` | Fija User-Agent | Probar respuestas distintas por UA |
| `curl -b cookies.txt -c cookies.txt` | Envía (`-b`) y guarda (`-c`) cookies | Mantener sesión autenticada |
| `curl -X POST -d 'a=b'` | Envía POST con datos form-urlencoded | Probar login o API |
| `curl -H 'Content-Type: application/json' -d '{...}'` | JSON en POST | APIs REST |
| `curl -H 'Authorization: Bearer ...'` | Envía token de autenticación | APIs protegidas |
| `curl --upload-file` | Sube un archivo (PUT) | Probar endpoints de upload |
| `curl --resolve HOST:443:IP` | Fuerza resolución DNS de un host sin tocar `/etc/hosts` | Probar **vhosts** en una IP concreta |
| `curl -k --path-as-is` | Ignora certificado TLS / no normaliza `../` | Probar path traversal ([[25-SERVICIOS-VULNERABLES/05 - Web Servidores y Aplicaciones]]) |
| `curl -w '%{http_code} %{size_download}\n'` | Imprime código HTTP, tamaño, tiempo | Medir respuestas en fuzzing |
| `wget -c --tries=3 -O` | Reanuda descargas (`-c`), reintentos, nombre de salida | Descargas grandes o inestables |
| `wget -r -np -nH` | Descarga recursiva, sin subir a padres (`-np`), sin crear directorio host (`-nH`) | Espejo de un directorio web |
| `jq '.'` / `jq -r '.token'` | Formatea JSON / extrae un valor sin comillas (`-r`) | Leer respuestas de API |
| `jq '.items[] \| {id,name}'` | Filtra y proyecta campos de un array | Extraer datos concretos |
| `jq '.. \| objects \| select(has("password"))'` | Busca recursivamente una clave en JSON grande | Encontrar secretos en respuestas |
| `python3 -m http.server 8000` | Servidor HTTP de `/tmp`/directorio actual | Servir payloads al laboratorio |
| `python3 -m json.tool` | Pretty-print de JSON | Validar/leer JSON |
| `os.urandom(32).hex()` / `openssl rand -hex 16` | Genera bytes aleatorios seguros | Contraseñas, tokens, salts |
| `base64` / `base32` / `xxd -p` | Codifica/decodifica Base64, Base32 y hexadecimal | Payloads, credenciales, flags CTF |
| `md5sum` / `sha256sum` / `sha512sum` | Calcula hashes de archivos o texto | Integridad, comparar con fuentes, IOC |
| `openssl passwd -6 -salt` | Genera hash SHA-512 crypt (`$6$`) para `/etc/shadow` | Laboratorio de usuarios |
| `date +%s` / `date -d @...` | Epoch a legible y viceversa | Correlacionar timestamps de logs |

### Compresión, procesos y shell avanzado

| Comando / flag | Para qué sirve | Detalle |
|---|---|---|
| `tar -czf` / `-xzf` / `-tf` | Comprime gzip / extrae / lista `.tar.gz` | `--exclude` para omitir carpetas |
| `zip -r` / `unzip -d` / `7z a` / `7z x` | Comprime y extrae ZIP / 7z | `zip -e` pide contraseña |
| `gzip -k` / `zcat` | Comprime conservando original / lee `.gz` sin descomprimir | `zcat archivo.gz \| grep ERROR` |
| `split -b 10M` / `cat parte_* >` | Divide / recompone archivos grandes | Transferencias con límites |
| `file` / `strings` / `binwalk` | Identifica tipo real / extrae texto legible / busca archivos embebidos | [[12-CTF/Metodologia por Tipo de Reto\|Forense y CTF]] |
| `ps auxf` | Árbol de procesos con usuario, CPU, memoria y comando | Ver qué lanza cada proceso |
| `pgrep -af` | Busca PIDs por nombre/línea de comando | Localizar proceso antes de `kill` |
| `kill` / `pkill -f` / `killall` | Envía señal por PID / por patrón / por nombre | `kill -9` solo si no responde a TERM |
| `nohup ... &` / `disown` | Ejecuta en background aunque cierres la sesión | Dejar escuchas o escaneos corriendo |
| `watch -n 1` | Repite un comando cada segundo | Monitorear puertos o cambios |
| `time` / `/usr/bin/time -v` | Mide duración / además memoria y CPU detallada | Comparar rendimiento |
| `pmap -x PID` / `/proc/PID/cmdline` / `/proc/PID/environ` | Mapa de memoria / argumentos / variables de entorno de un proceso | **Forense:** encontrar secretos en `environ` |
| `: "${VAR:=default}"` / `${VAR:-fallback}` | Asigna si está vacía / usa valor por defecto sin asignar | Scripts robustos con `set -u` |
| `${VAR##*/}` / `${VAR%.*}` / `${VAR//a/b}` | Basename / quita extensión / reemplaza substring | Manipulación de rutas sin `basename`/`sed` |
| `for ...; do ...; done` / `while read` | Bucles sobre rangos, archivos o líneas | Automatizar tareas |
| `<(sort a)` (*process substitution*) | Trata la salida de un comando como archivo | `diff <(sort a) <(sort b)` |
| `mktemp -d` + `trap 'rm -rf "$TMPDIR"' EXIT` | Crea directorio temporal único y lo borra al salir | Scripts limpios y seguros |
| `autoload -Uz compinit && compinit` (Zsh) | Activa el sistema de autocompletado | Primer arranque de Zsh |
| `setopt EXTENDED_GLOB` (Zsh) | Habilita `**/*.log` recursivo, `^` negación y alternancias | Potenciar globbing |
| `bindkey -e` (Zsh) | Atajos de teclado estilo Emacs (`Ctrl+A`, `Ctrl+E`) | Compatibilidad con Bash |

Ver [[24-COMANDS/01 - Kali Linux Esencial|Kali Linux Esencial]], [[24-COMANDS/04 - Red Networking y Tunneles|Red y Tunneles]].
