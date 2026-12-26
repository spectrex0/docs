---
tags: [kali, debian, apt, comandos, pentest, linux]
---

# 01 - Kali Linux Esencial

Kali Linux (Debian-based, rolling). Referencia rápida de sistema, paquetes, herramientas ofensivas, radio y virtualización.

> Solo en laboratorio propio, CTF o auditoría autorizada. Ver [[00-INDEX/INDEX|Scope y autorización]].

## Información del sistema

```sh
uname -a
cat /etc/os-release
cat /etc/debian_version
cat /etc/kali-release 2>/dev/null
hostnamectl
lsb_release -a                       # si está instalado
date; timedatectl status
uptime
free -h
df -hT
lsblk -f
lscpu | head -30
lspci -nnk
lsusb
dmidecode -t system                  # requiere root
getent hosts $(hostname)
whoami; id; groups; sudo -l
last -a | head -20                   # últimos logins
lastlog
```

## APT y gestión de paquetes

```sh
sudo apt update
sudo apt upgrade -y
sudo apt full-upgrade -y             # dist-upgrade moderno
sudo apt autoremove --purge -y
sudo apt clean && sudo apt autoclean

# Buscar / instalar / info
apt search <keyword>
apt-cache policy <pkg>
apt-cache show <pkg>
apt-cache depends <pkg>
apt-cache rdepends <pkg>
sudo apt install -y <pkg1> <pkg2>
sudo apt install --no-install-recommends <pkg>
sudo apt reinstall <pkg>
sudo apt remove <pkg>                # deja config
sudo apt purge <pkg>                 # borra config
sudo apt-mark hold <pkg>             # congelar versión
sudo apt-mark unhold <pkg>

# Qué paquete aporta un archivo / a qué paquete pertenece
dpkg -S /usr/bin/nmap
dpkg -L nmap
dpkg -l | grep -i <pkg>
dpkg --configure -a                  # reparar dpkg roto
sudo apt --fix-broken install
sudo dpkg -i paquete.deb

# Añadir repo / clave / PPA-style
sudo apt-add-repository contrib non-free
echo 'deb http://http.kali.org/kali kali-rolling main contrib non-free' | sudo tee /etc/apt/sources.list.d/kali.list
curl -fsSL https://URL/key.asc | sudo gpg --dearmor -o /usr/share/keyrings/repo.gpg
```

### Meta-paquetes de Kali

```sh
sudo apt install -y kali-tools-top10
sudo apt install -y kali-tools-information-gathering
sudo apt install -y kali-tools-vulnerability
sudo apt install -y kali-tools-web
sudo apt install -y kali-tools-database
sudo apt install -y kali-tools-passwords
sudo apt install -y kali-tools-wireless
sudo apt install -y kali-tools-reverse-shells
sudo apt install -y kali-tools-post-exploitation
sudo apt install -y kali-tools-social-engineering
sudo apt install -y kali-tools-reporting
sudo apt install -y kali-linux-default   # instalación completa estándar
sudo apt install -y kali-linux-everything # TODO (pesa mucho)
apt-cache search '^kali-tools'
```

### Herramientas esenciales a instalar si faltan

```sh
sudo apt install -y \
  nmap masscan netcat-traditional netcat-openbsd socat tcpdump tshark wireshark \
  ffuf gobuster feroxbuster dirsearch nikto sqlmap whatweb nuclei httpx \
  hydra john hashcat hashid crackmapexec enum4linux-ng smbclient rpcclient \
  impacket-scripts bloodhound-python certipy-ad kerbrute \
  metasploit-framework responder \
  aircrack-ng hcxdumptool hcxpcapngtool wifite2 bettercap \
  binwalk foremost exiftool steghide strings radare2 gdb gef \
  python3-pip python3-venv jq tmux vim zsh bash-completion rlwrap \
  docker.io docker-compose vlc libreoffice
```

## Usuarios, permisos y sudo

```sh
sudo -i                              # shell root con entorno
sudo -s                              # shell root sin cambiar entorno
sudo -u USER comando
sudo -l                              # qué puede hacer tu usuario
sudo visudo                          # editar sudoers con validación
sudo usermod -aG sudo USER
sudo usermod -aG docker USER         # riesgo: equivale a root
sudo useradd -m -s /bin/bash USER
sudo passwd USER
sudo passwd -l USER                  # bloquear (!)
sudo passwd -u USER
sudo chage -l USER                   # caducidad de contraseña
sudo deluser --remove-home USER
groups USER
id USER
```

## Servicios y systemd (Kali)

```sh
sudo systemctl status ssh
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh
sudo systemctl enable ssh
sudo systemctl disable ssh
sudo systemctl enable --now ssh
sudo systemctl list-unit-files --type=service --state=enabled
sudo systemctl list-units --type=service --state=running
systemctl is-active --quiet ssh && echo UP
sudo systemctl mask bluetooth       # desactivar de forma dura
sudo systemctl unmask bluetooth
sudo systemctl daemon-reload
sudo journalctl -xe
sudo journalctl -u ssh -n 50 -f
sudo journalctl --since "1 hour ago" --no-pager
sudo journalctl -b -1               # arranque anterior
sudo journalctl --disk-usage
sudo journalctl --vacuum-time=7d
hostnamectl set-hostname kali-lab
```

## Red en Kali

```sh
ip -br a
ip a show dev eth0
ip route show
ip neigh
sudo ip link set eth0 up
sudo ip addr add 192.168.1.50/24 dev eth0
sudo ip route add default via 192.168.1.1
sudo resolvectl status
cat /etc/resolv.conf
sudo nmcli device status
sudo nmcli con show
sudo nmcli con up "Wired connection 1"
sudo nmcli dev wifi list
sudo nmcli dev wifi connect "SSID" password "REDACTED"
sudo dhclient -v eth0
sudo systemctl restart NetworkManager
sudo systemctl stop NetworkManager  # útil para aircrack-ng / monitor mode
```

## Modo monitor y Wi-Fi (aircrack-ng)

```sh
sudo airmon-ng check kill
sudo airmon-ng start wlan0
iw dev
sudo ip link set wlan0mon down
sudo iw wlan0mon set type monitor
sudo ip link set wlan0mon up

# Captura y análisis
sudo airodump-ng wlan0mon
sudo airodump-ng -c 6 --bssid AA:BB:CC:DD:EE:FF -w capture wlan0mon
sudo aireplay-ng -0 2 -a AA:BB:CC:DD:EE:FF wlan0mon   # deauth (solo lab propio)
sudo aircrack-ng -w /usr/share/wordlists/rockyou.txt capture-01.cap
sudo airolib-ng ...

# WPS / PMKID
sudo wash -i wlan0mon
sudo wifite --kill
sudo hcxdumptool -i wlan0mon -o pmkid.pcapng --enable_status=1
hcxpcapngtool -o pmkid.22000 pmkid.pcapng
hashcat -m 22000 pmkid.22000 /usr/share/wordlists/rockyou.txt

# Bluetooth
sudo hciconfig hci0 up
sudo hcitool scan
bluetoothctl scan on
sudo bettercap -iface wlan0mon
```

## Virtualización y laboratorio

```sh
# VirtualBox / VMware / QEMU/KVM
VBoxManage list vms
VBoxManage startvm "VM" --type headless
VBoxManage controlvm "VM" poweroff
VBoxManage snapshot "VM" take "antes-del-exploit"
VBoxManage snapshot "VM" restore "antes-del-exploit"
VBoxManage modifyvm "VM" --nic1 hostonly

virsh list --all
virsh start VM
virsh shutdown VM
virsh snapshot-create-as VM snap1
virsh snapshot-revert VM snap1
virt-manager

# Redes de laboratorio
ip route add 10.10.10.0/24 via 192.168.1.1
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

## Wordlists y recursos de Kali

```sh
ls /usr/share/wordlists/
sudo gzip -d /usr/share/wordlists/rockyou.txt.gz
ls /usr/share/seclists/               # si install kali-linux-everything / seclists
ls /usr/share/nmap/scripts/ | head
ls /usr/share/metasploit-framework/modules/exploits/
locate rockyou.txt                    # sudo updatedb primero
```

## Python, Ruby, Go y herramientas propias

```sh
python3 --version
python3 -m venv .venv && source .venv/bin/activate
pip install --break-system-packages -r requirements.txt
pipx install <tool>                   # aislado, recomendado en Kali actual
gem install <gem>
go install github.com/user/tool@latest
sudo update-alternatives --config python3
```

## Pantalla, teclado y escritorio

```sh
setxkbmap es
localectl set-x11-keymap es
xrandr --listmonitors
xrandr --output HDMI-1 --mode 1920x1080
fc-list : family | sort -u | head
sudo systemctl set-default multi-user.target  # arrancar sin GUI (ahorra RAM)
sudo systemctl set-default graphical.target
sudo systemctl restart gdm3
```

## Logs y resolución de problemas

```sh
sudo tail -f /var/log/syslog
sudo tail -f /var/log/auth.log
sudo tail -f /var/log/kern.log
sudo dmesg -T | tail -50
sudo dmesg -w
grep -iE 'error|fail|denied' /var/log/syslog | tail -50
sudo ss -tulpn | sort -k5
sudo lsof -i -P -n | grep LISTEN
sudo fuser -k 4444/tcp                # matar proceso que ocupa puerto
sudo apt install -y --reinstall <pkg>
sudo dpkg --configure -a
sudo fsck -f /dev/sda1
sudo badblocks -v /dev/sdb
sudo smartctl -a /dev/sda
```

## Limpieza y OPSEC de laboratorio

```bash
# Antes de cerrar un ejercicio: borrar artefactos propios
rm -f /tmp/shell.elf /tmp/shell.exe /tmp/shell.php
history -c; unset HISTFILE
sudo journalctl --vacuum-time=1d
```

## ¿Para qué sirve cada comando?

### Información del sistema

| Comando | Para qué sirve | Cuándo usarlo |
|---|---|---|
| `uname -a` | Muestra kernel, versión, hostname, arquitectura y fecha de compilación | Al llegar a una máquina: saber qué kernel y arquitectura tienes (crítico para exploits, ver [[07-PRIVESC-LINUX/Kernel Exploits]]) |
| `cat /etc/os-release` | Muestra distro, versión, nombre código y URLs | Identificar si es Kali, Debian, Ubuntu, Arch… y la versión exacta |
| `cat /etc/debian_version` | Versión base de Debian | Confirmar la rama Debian en derivadas |
| `cat /etc/kali-release` | Versión específica de Kali y su toolshed | Verificar la Release de Kali |
| `hostnamectl` | Nombre de máquina, distro, kernel, firmware y timezone (systemd) | Resumen rápido del sistema en una sola salida |
| `lsb_release -a` | Estándar LSB de distro/versión | Alternativa portable a `/etc/os-release` |
| `date` / `timedatectl status` | Fecha/hora y sincronización NTP | Comprobar reloj antes de certificados TLS, logs o tokens caducados |
| `uptime` | Tiempo encendido, usuarios activos y carga media (1/5/15 min) | Saber si el equipo reinició o está sobrecargado |
| `free -h` | RAM libre/usada, swap y buffer/cache en formato legible | Detectar falta de memoria antes de compilar o levantar VMs |
| `df -hT` | Espacio libre por partición y tipo de filesystem (`-T`) | Evitar quedarse sin disco al descargar wordlists o capturas |
| `lsblk -f` | Discos, particiones, puntos de montaje y UUID con filesystem | Identificar discos antes de montar, formatear o hacer `dd` |
| `lscpu` | Arquitectura, núcleos, hilos, flags de CPU (NX, SMEP…) | Elegir payloads y evaluar mitigaciones de CPU |
| `lspci -nnk` | Dispositivos PCI con IDs (`-nn`) y driver cargado (`-k`) | Identificar GPU, Wi-Fi, Ethernet y su driver |
| `lsusb` | Dispositivos USB conectados | Ver adaptadores Wi-Fi USB o llaves de hardware |
| `dmidecode -t system` | Información de BIOS/fabricante/serial (requiere root) | Inventario físico o VM (detecta si estás en VirtualBox/QEMU) |
| `getent hosts $(hostname)` | Resuelve el nombre local del equipo | Comprobar resolución del hostname en `/etc/hosts` |
| `whoami` / `id` / `groups` | Usuario efectivo, UID/GID y grupos a los que perteneces | **Primero que haces** tras obtener una shell: saber tu nivel de acceso |
| `sudo -l` | Lista los comandos que tu usuario puede ejecutar con sudo | Buscar escalada de privilegios ([[07-PRIVESC-LINUX/Sudo Misconfigurations]]) |
| `last -a` | Historial de inicios de sesión con IP de origen | Ver quién entró y desde dónde (triage / forense) |
| `lastlog` | Último login de cada usuario del sistema | Detectar cuentas nunca usadas o accesos recientes |

### APT y paquetes

| Comando | Para qué sirve | Detalle de flags |
|---|---|---|
| `apt update` | Actualiza el índice de paquetes disponibles (no instala nada) | Siempre antes de `install`/`upgrade` |
| `apt upgrade -y` | Actualiza paquetes instalados sin eliminar los que requieren nuevos deps | `-y` responde «sí» automáticamente |
| `apt full-upgrade -y` | Actualiza y puede instalar/quitar paquetes para resolver dependencias | Equivale al antiguo `dist-upgrade`; en rolling (Kali) es preferible |
| `apt autoremove --purge -y` | Elimina dependencias huérfanas y sus archivos de config | `--purge` borra también configuración residual |
| `apt clean` / `apt autoclean` | Borra caché de `.deb` descargados (`clean` todo, `autoclean` solo obsoletos) | Liberar espacio en `/var/cache/apt/archives` |
| `apt search <kw>` | Busca paquetes por nombre o descripción en los índices | Local, no requiere root |
| `apt-cache policy <pkg>` | Muestra versiones instalada/candidata y prioridad de repos | Saber de qué repo viene un paquete y si hay update |
| `apt-cache show <pkg>` | Ficha completa: descripción, dependencias, tamaño, maintainer | Leer qué hace un paquete antes de instalarlo |
| `apt-cache depends` / `rdepends` | Dependencias hacia adelante / paquetes que dependen de él | Ver impacto antes de `purge` |
| `apt install -y <pkg>` | Instala uno o varios paquetes | `--no-install-recommends` evita paquetes sugeridos (instalación mínima) |
| `apt reinstall <pkg>` | Reinstala un paquete conservando la configuración | Reparar archivos corruptos |
| `apt remove <pkg>` | Desinstala el binario pero **deja** `/etc` | Para conservar configs |
| `apt purge <pkg>` | Desinstala y **borra** la configuración | Limpieza total del paquete |
| `apt-mark hold <pkg>` | Congela la versión para que `upgrade` no la toque | Útil con drivers o herramientas que se rompen al actualizar |
| `apt-mark unhold <pkg>` | Libera un paquete congelado | Volver a permitir actualizaciones |
| `dpkg -S /usr/bin/nmap` | Dice **qué paquete** aporta ese archivo | Identificar el origen de un binario |
| `dpkg -L nmap` | Lista **todos los archivos** instalados por un paquete | Saber dónde están sus wordlists, scripts o configs |
| `dpkg -l` | Lista todos los paquetes con estado (`ii`, `rc`, …) | `grep` para buscar o detectar paquetes a medio instalar |
| `dpkg --configure -a` | Termina la configuración de paquetes pendientes | Reparar un `apt` interrumpido |
| `apt --fix-broken install` | Resuelve dependencias rotadas | Tras instalar un `.deb` a mano con dependencias faltantes |
| `dpkg -i paquete.deb` | Instala un paquete `.deb` local | No resuelve deps por sí solo |
| `apt-add-repository` | Añade un repositorio (o componente `contrib non-free`) | Habilitar firmware o mains de terceros |
| `tee /etc/apt/sources.list.d/kali.list` | Escribe la línea `deb ...` del repo (con `sudo` vía pipe) | Añadir un mirror oficial de Kali |
| `gpg --dearmor -o ...` | Convierte una clave ASCII armada a formato binario `.gpg` | Añadir la clave de firma de un repo externo de forma segura |

### Users, sudo y systemd

| Comando | Para qué sirve | Detalle |
|---|---|---|
| `sudo -i` | Abre un shell root **con el entorno de root** (`/root`, PATH de root) | Para administración como root |
| `sudo -s` | Abre un shell root **conservando tu entorno** | Útil cuando tus variables/projecto deben seguir activas |
| `sudo -u USER cmd` | Ejecuta un comando como otro usuario | Probar permisos o correrse como `www-data` |
| `sudo visudo` | Edita `/etc/sudoers` validando la sintaxis antes de guardar | **Nunca** editar sudoers con `vim` directo: un error te deja sin sudo |
| `usermod -aG GROUP USER` | Añade usuario a un grupo **sin quitarle los demás** (`-a` obligatorio) | Dar acceso a `sudo`, `docker`, `wireshark`… |
| `useradd -m -s /bin/bash USER` | Crea usuario con directorio home (`-m`) y shell bash | Crear cuentas de laboratorio |
| `passwd USER` / `-l` / `-u` | Cambia clave / bloquea con `!` / desbloquea | `passwd -l` es la forma segura de «desactivar» login por password |
| `chage -l USER` | Muestra caducidad de contraseña y última cambio | Política de contraseñas / lockout |
| `deluser --remove-home USER` | Borra usuario y su `/home` | Limpieza de lab |
| `systemctl status/start/stop/restart` | Consulta o controla un servicio systemd | `status` muestra estado, PID, logs recientes y units relacionadas |
| `systemctl enable/disable` | Hace que un servicio arranque (o no) al boot | `enable --now` = enable + start en un paso |
| `list-unit-files --state=enabled` / `list-units --state=running` | Qué servicios están activados al arrancar / corriendo ahora | Auditoría de superficie de ataque |
| `systemctl is-active --quiet` | Devuelve código 0 si está activo, sin imprimir | Ideal para scripts `&& echo UP` |
| `systemctl mask/unmask` | Enlaza la unit a `/dev/null` (imposible de arrancar) | Desactivar Bluetooth/Wi-Fi de forma permanente |
| `systemctl daemon-reload` | Recarga archivos `.service` tras editarlos | Obligatorio antes de `restart` tras cambiar una unit |
| `journalctl -xe` | Logs del sistema con explicación y más contexto (`-x -e`, al final) | Ver por qué falló un servicio |
| `journalctl -u ssh -n 50 -f` | Últimas 50 líneas del servicio ssh y **sigue** en vivo (`-f`) | Monitorear intentos de login |
| `journalctl --since "1 hour ago"` / `-b -1` | Logs desde hace una hora / del arranque anterior | Investigar un reinicio o incidente |
| `journalctl --disk-usage` / `--vacuum-time=7d` | Cuánto ocupan los logs / borrar los de más de 7 días | Liberar espacio / limpieza de OPSEC |
| `hostnamectl set-hostname` | Cambia el nombre del equipo | Identificar máquinas del lab |

### Red, Wi-Fi, virtualización y logs

| Comando | Para qué sirve | Detalle |
|---|---|---|
| `ip -br a` | Resumen breve (`-br`) de interfaces y IPs | Primer comando de red |
| `ip a show dev eth0` / `ip route show` / `ip neigh` | Detalles de interfaz / tabla de rutas / vecinos ARP | Diagnosticar conectividad |
| `ip link set eth0 up` / `ip addr add ...` / `ip route add default via ...` | Levantar interfaz / asignar IP / fijar gateway | Configuración manual sin NetworkManager |
| `resolvectl status` / `/etc/resolv.conf` | DNS efectivo y servidores configurados |Resolver nombres |
| `nmcli device status` / `con show` / `con up` | Estado y control de conexiones de NetworkManager | Gestionar red sin GUI |
| `nmcli dev wifi list` / `connect` | Listar redes Wi-Fi / conectarse con contraseña | `password "REDACTED"` para no dejarla en el historial |
| `dhclient -v eth0` | Pide IP por DHCP con salida detallada | Cuando no hay servidor DHCP o la IP caducó |
| `airmon-ng check kill` | Mata procesos que interfieren con modo monitor | Antes de `airmon-ng start` |
| `airmon-ng start wlan0` | Crea `wlan0mon` en modo monitor | Capturar tráfico 802.11 (solo lab propio) |
| `iw dev` / `iw wlan0mon set type monitor` | Muestra interfaces inalámbricas / cambia a modo monitor | Alternativa moderna a `airmon-ng` |
| `airodump-ng` | Captura paquetes y muestra APs, canales, clientes y handshake | `-c` canal, `--bssid` AP, `-w` prefijo de archivo `.cap` |
| `aireplay-ng -0 2 -a BSSID` | Envía 2 deautenticaciones para forzar un handshake | **Solo en redes propias**; en redes ajenas es ilegal |
| `aircrack-ng -w rockyou.txt capture.cap` | Prueba contraseñas del handshake contra un diccionario | Cracking WPA/WPA2 offline |
| `wash -i wlan0mon` | Detecta routers con WPS activo | Evaluar WPS (solo lab) |
| `wifite --kill` | Automatiza escaneo/ataque Wi-Fi y mata procesos conflictivos | Lab propio |
| `hcxdumptool` / `hcxpcapngtool` | Captura hashes PMKID / convierte pcapng a formato Hashcat `22000` | Ataque sin clientes conectados |
| `hashcat -m 22000` | Crackea hashes WPA/PMKID (`-m 22000`) | Con `rockyou.txt` o diccionario propio |
| `hciconfig hci0 up` / `hcitool scan` / `bluetoothctl scan on` | Activar adaptador BT / escanear dispositivos clásicos / BLE | Auditoría Bluetooth de lab |
| `bettercap -iface wlan0mon` | Framework de ataques y MITM Wi-Fi/red | Lab aislado |
| `VBoxManage list/startvm/controlvm/snapshot/modifyvm` | Lista, arranca, apaga, toma/restaura snapshots y configura red de VMs | **Snapshots antes de cada exploit**; `--nic1 hostonly` para aislar |
| `virsh list/start/shutdown/snapshot-create-as/snapshot-revert` | Equivalente para KVM/QEMU/libvirt | Gestión de VMs de laboratorio |
| `virt-manager` | GUI para gestionar VMs KVM | Alternativa visual a `virsh` |
| `sysctl -w net.ipv4.ip_forward=1` | Activa reenvío IPv4 (router/pivot) | Necesario para NAT y pivoting |
| `iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE` | Enmascara la IP interna al salir por `eth0` | Dar Internet a VMs en NAT |
| `gzip -d rockyou.txt.gz` | Descomprime la wordlist de Kali | Primera vez que vas a usar `rockyou.txt` |
| `locate` / `sudo updatedb` | Busca archivos en la BD local / actualiza esa BD | Encontrar wordlists y scripts rápido |
| `python3 -m venv .venv && source .venv/bin/activate` | Crea y activa entorno Python aislado | Evitar mezclar dependencias de herramientas |
| `pip install --break-system-packages` | Instala paquetes Python en el sistema (PEP 668) | En Kali, mejor usar `pipx` o `venv` |
| `pipx install <tool>` | Instala herramientas CLI Python en entornos aislados | Recomendado para herramientas pentest |
| `gem install` / `go install ...@latest` | Instala herramientas Ruby / Go | Alternativas según el lenguaje del proyecto |
| `update-alternatives --config python3` | Elige qué versión de `python3` usa el sistema | Corregir conflictos de versiones |
| `setxkbmap es` / `localectl set-x11-keymap es` | Cambia distribución de teclado a español (X11 / systemd) | Para escribir `ñ`, `@`, `#` correctamente |
| `xrandr --listmonitors` / `--output ... --mode` | Lista monitores / cambia resolución | Configurar pantalla en X11 |
| `fc-list : family \| sort -u` | Lista fuentes instaladas | Elegir tipografía para reportes |
| `systemctl set-default multi-user.target` / `graphical.target` | Arrancar sin / con entorno gráfico | Ahorrar RAM en labs sin GUI |
| `tail -f /var/log/syslog,auth.log,kern.log` | Sigue en vivo logs generales, de autenticación y del kernel | `auth.log` = SSH/sudo; `kern.log` = drivers/kernel |
| `dmesg -T` / `dmesg -w` | Mensajes del kernel con timestamp legible (`-T`) / en vivo (`-w`) | Ver errores de Wi-Fi, USB, OOM, panic |
| `ss -tulpn` / `lsof -i -P -n` | Puertos abiertos con PID y nombre (`-p`), o archivos de red | Saber qué.service escucha y en qué puerto |
| `fuser -k 4444/tcp` | Mata al proceso que ocupa el puerto 4444 | Liberar listener antes de reintentar |
| `fsck -f /dev/sda1` / `badblocks -v /dev/sdb` / `smartctl -a /dev/sda` | Reparar/verificar filesystem / buscar sectores malos / salud SMART | Diagnóstico de discos (¡no en montados!) |
| `rm -f /tmp/shell.*` / `history -c; unset HISTFILE` | Borra payloads temporales y el historial del shell | Limpieza de OPSEC al cerrar el laboratorio |

Ver [[24-COMANDS/03 - Bash Zsh y One-Liners|One-Liners]], [[24-COMANDS/05 - Recon y Enumeracion|Recon y Enumeración]] y [[25-SERVICIOS-VULNERABLES/README|Servicios Vulnerables]].
