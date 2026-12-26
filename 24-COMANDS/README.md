---
tags: [pentest, comandos, cheat-sheet, kali, arch, linux, shell]
---

# 24 - COMANDS

Colección masiva de comandos útiles para **Kali Linux**, **Arch Linux**, Debian/Ubuntu, Fedora y cualquier distro derivada, más shell, redes, recon, Docker, Git y Windows/PowerShell.

> Todo el contenido asume **pentesting autorizado, CTF, laboratorio propio o administración de sistemas propios**. Ver [[00-INDEX/INDEX|INDEX]] y convenciones del vault.

## Índice

| Archivo | Contenido |
|---|---|
| [[24-COMANDS/01 - Kali Linux Esencial\|01 - Kali Linux Esencial]] | `apt`, meta-paquetes, servicios, redes inalámbricas, virtualización, logs, troubleshooting |
| [[24-COMANDS/02 - Arch Linux y Pacman\|02 - Arch Linux y Pacman]] | `pacman`, AUR, `yay`/`paru`, mirrors, keyring, systemd-boot, snapshots, downgrade |
| [[24-COMANDS/03 - Bash Zsh y One-Liners\|03 - Bash Zsh y One-Liners]] | `find`, `grep`, `sed`, `awk`, `jq`, `curl`, Python one-liners, encode/decode, bucles |
| [[24-COMANDS/04 - Red Networking y Tunneles\|04 - Red Networking y Tunneles]] | `ip`, `ss`, `tcpdump`, `nftables`, SSH tunnels, `socat`, `nmcli`, WireGuard |
| [[24-COMANDS/05 - Recon y Enumeracion\|05 - Recon y Enumeracion]] | Nmap/NSE, masscan, ffuf, subdominios, SMB, LDAP, SNMP, SQLi, hashes |
| [[24-COMANDS/06 - Administracion Linux y Forense\|06 - Administracion Linux y Forense]] | systemd, cron, permisos, SUID, discos/LVM, Docker, `strace`, `lsof`, hardening |
| [[24-COMANDS/07 - Docker Git y Productividad\|07 - Docker Git y Productividad]] | Docker/Compose, Git avanzado, tmux, vim, rsync, compresión |
| [[24-COMANDS/08 - Contrasenas Hashes y Cracking\|08 - Contrasenas Hashes y Cracking]] | Hydra, John, Hashcat, wordlists, identificación de hashes, Kerberos |
| [[24-COMANDS/09 - Windows y PowerShell\|09 - Windows y PowerShell]] | PowerShell, CMD, red, servicios, registry, event logs, AD |

## Convenciones

- `TARGET` / `TARGET_IP`: objetivo **dentro del scope autorizado**.
- `ATTACKER_IP` / `LHOST`: IP del atacante o laboratorio.
- `USER`, `PASSWORD`, `DOMAIN`, `DC_IP`, `LPORT`: sustituir por valores reales del lab.
- `REDACTED`: nunca pegues secretos reales en notas sincronizadas.

## Top 30 de rescate rápido

```sh
# Sistema
uname -a; cat /etc/os-release; hostnamectl; uptime; free -h; df -hT; lsblk
sudo apt update && sudo apt upgrade -y            # Kali / Debian
sudo pacman -Syu && yay -Syu                      # Arch
ip -br a; ip r; ss -tulpn; cat /etc/resolv.conf

# Recon de red local
nmap -sn 192.168.1.0/24
nmap -sC -sV -oA scan TARGET_IP
nmap --script vuln TARGET_IP

# Web
curl -iL --compressed -A 'Mozilla/5.0' http://TARGET/
ffuf -u http://TARGET/FUZZ -w /usr/share/wordlists/dirb/common.txt -mc all -fs 0

# Escucha y transferencia
nc -lvnp 4444
rlwrap nc -lvnp 4444
python3 -m http.server 8000
scp file USER@TARGET:/tmp/ && rsync -avz --progress ./dir USER@TARGET:/tmp/

# Procesos y archivos
ps auxf; lsof -i :80; ss -tulpn | grep LISTEN
find / -perm -4000 -type f 2>/dev/null
grep -RnI 'palabra' /ruta/ 2>/dev/null
tar -czf backup.tgz /ruta/ && tar -xzf backup.tgz -C /destino/

# Permisos y servicios
sudo systemctl status ssh; sudo journalctl -xeu ssh
sudo chmod 600 clave; sudo chown USER:USER archivo
```

### ¿Para qué sirve cada uno del Top 30?

| Comando | Para qué sirve |
|---|---|
| `uname -a` | Kernel, arquitectura y hostname (base para elegir exploits y payloads) |
| `cat /etc/os-release` | Distro y versión exacta |
| `hostnamectl` | Resumen systemd de máquina, OS, kernel y zona horaria |
| `uptime` | Tiempo encendido y carga media del sistema |
| `free -h` | RAM y swap disponibles en formato legible |
| `df -hT` | Espacio libre y tipo de cada partición |
| `lsblk` | Discos, particiones y puntos de montaje |
| `apt update && upgrade` | Refresca índices y actualiza paquetes en Kali/Debian |
| `pacman -Syu && yay -Syu` | Actualiza repos oficiales y paquetes AUR en Arch |
| `ip -br a` / `ip r` | Interfaces con IP / tabla de rutas |
| `ss -tulpn` | Puertos abiertos con el proceso que los escucha |
| `cat /etc/resolv.conf` | Servidores DNS configurados |
| `nmap -sn RED` | Descubre hosts vivos en la subred sin escanear puertos |
| `nmap -sC -sV -oA` | Scripts por defecto + versiones + guarda salida en 3 formatos |
| `nmap --script vuln` | Prueba CVEs conocidos con NSE |
| `curl -iL --compressed -A ...` | Pide una URL siguiendo redirecciones, mostrando headers y con User-Agent de navegador |
| `ffuf -u http://TARGET/FUZZ -w common.txt -mc all -fs 0` | Descubre directorios y archivos por fuerza bruta (`FUZZ` = palabra del diccionario), mostrando todos los códigos excepto respuestas vacías |
| `nc -lvnp 4444` / `rlwrap nc ...` | Escucha una reverse shell (`rlwrap` añade historial y flechas) |
| `python3 -m http.server 8000` | Comparte el directorio actual por HTTP para servir binarios al lab |
| `scp` / `rsync -avz --progress` | Copia archivos / sincroniza carpetas por SSH solo con lo que cambió |
| `ps auxf` / `lsof -i :80` | Árbol de procesos / quién usa el puerto 80 |
| `find / -perm -4000` | Localiza binarios SUID para [[07-PRIVESC-LINUX/SUID SGID Capabilities\|PrivEsc Linux]] |
| `grep -RnI 'palabra' /ruta/` | Busca texto en archivos recursivamente sin binarios |
| `tar -czf` / `-xzf` | Comprime / extrae un respaldo `.tar.gz` |
| `systemctl status ssh` / `journalctl -xeu ssh` | Estado del servicio SSH y sus logs recientes |
| `chmod 600` / `chown USER:USER` | Permisos de clave privada / cambia dueño de un archivo |

Cada archivo de esta carpeta incluye al final una sección **«¿Para qué sirve cada comando?»** con la explicación de todos los comandos y flags usados, además del cuándo conviene usarlos.

## Relación con el resto del vault

- Servicios vulnerables y versiones: [[25-SERVICIOS-VULNERABLES/README|25 - SERVICIOS VULNERABLES]]
- Reverse shells: [[05-REVERSE-SHELLS/Listeners y Payloads|Listeners y Payloads]]
- Post-exploitation: [[06-POST-EXPLOITATION/Credential Dumping y Pivoting|Credential Dumping y Pivoting]]
- Setup de servidores: [[16-SETUP-Y-SERVICIOS/01 - Servidor Linux desde Cero|Servidor Linux desde Cero]]
