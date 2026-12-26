---
tags: [linux, admin, systemd, forense, privesc, comandos]
---

# 06 - Administracion Linux y Forense

Administración diaria, diagnóstico, permisos, escalada local en lab autorizado y primeros pasos de respuesta a incidentes.

## Discos, particiones, montajes y LVM

```sh
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT,UUID
df -hT; df -i                        # inodos
du -sh /var/* | sort -rh | head -20
du -ah /ruta | sort -rh | head -30
findmnt
mount | column -t
sudo mount -o loop imagen.iso /mnt/iso
sudo umount /mnt/iso
sudo fdisk -l
sudo parted -l
sudo gdisk -l /dev/sda
sudo blkid
sudo e2label /dev/sda1
sudo tune2fs -l /dev/sda1 | grep -i 'mount count'
sudo fsck -f -y /dev/sda1
sudo badblocks -sv /dev/sdb
sudo smartctl -a /dev/sda

# LVM
pvs; vgs; lvs
sudo pvcreate /dev/sdb
sudo vgextend vg0 /dev/sdb
sudo lvextend -l +100%FREE /dev/vg0/root
sudo resize2fs /dev/vg0/root         # ext4
sudo xfs_growfs /                    # xfs

# swap
swapon --show; free -h
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
sudo sysctl vm.swappiness=10
```

## Usuarios, grupos y permisos

```sh
cat /etc/passwd; cat /etc/group; sudo cat /etc/shadow
getent passwd USER; getent group GROUP
sudo useradd -m -s /bin/bash -G sudo USER
sudo adduser USER
sudo usermod -aG GROUP USER
sudo usermod -s /sbin/nologin USER
sudo passwd -l USER                  # candado '!' (seguro)
sudo passwd -u USER
sudo chage -l USER
sudo lastlog; last; who; w

chmod 755 archivo; chmod 600 clave; chmod +x script.sh
chmod u=rwx,g=rx,o= archivo
chmod -R go-w /ruta
chown USER:GROUP archivo; chown -R USER:GROUP /ruta
umask; umask 077
stat archivo
lsattr archivo; sudo chattr +i archivo   # inmutable
getfacl archivo; setfacl -m u:USER:rwx archivo

# Hardening / auditoría local (solo sistemas propios o lab)
find / -perm -4000 -type f -exec ls -la {} \; 2>/dev/null
find / -perm -2000 -type f -exec ls -la {} \; 2>/dev/null
find / -type f -perm -o=w ! -type l 2>/dev/null | head -50
find / -type d -perm -o=w 2>/dev/null | head -30
getcap -r / 2>/dev/null
sudo -l
grep -rN 'NOPASSWD' /etc/sudoers /etc/sudoers.d/ 2>/dev/null
crontab -l; sudo crontab -l; ls -la /etc/cron*; cat /etc/crontab
systemctl list-timers --all
```

## Procesos, señales y recursos

```sh
ps auxf
ps -eo user,pid,ppid,pcpu,pmem,stat,cmd --sort=-pcpu | head -20
pgrep -af '<patrón>'
top -H -p PID
htop; btop; glances
lsof -p PID
ls -la /proc/PID/fd/
readlink -f /proc/PID/exe
cat /proc/PID/status | grep -E 'Name|Uid|PPid|State|Cap'
strace -f -e trace=file,network -p PID
strace -f -o trace.log comando
perf top
kill -l                             # lista de señales
kill -TERM PID; kill -KILL PID
pkill -u USER
ulimit -a; ulimit -n 65535
```

## systemd avanzado

```sh
systemctl list-units --all --type=service
systemctl status --full --no-pager SERVICIO
systemctl cat SERVICIO
systemctl show SERVICIO -p ExecStart -p User -p Environment
sudo systemctl edit SERVICIO        # override drop-in
sudo systemctl daemon-reexec
sudo systemctl reset-failed
systemd-analyze security SERVICIO
systemd-analyze blame | head -20
sudo journalctl -u SERVICIO --since today -o json | jq .
sudo journalctl _PID=PID
sudo journalctl -k                  # mensajes del kernel
```

## Logs y responder a incidentes (triage básico)

```sh
# Dónde mirar
/var/log/auth.log       # Debian/Kali
/var/log/secure         # RHEL/Fedora
/var/log/syslog         # Debian/Kali
/var/log/messages       # Arch/Alpine
/var/log/journal/       # journald binario

# Eventos de interés
sudo grep -iE 'Failed password|Accepted password|invalid user|sudo:|su:' /var/log/auth.log | tail -50
sudo journalctl -u sshd --since '24 hours ago' | grep -iE 'accepted|failed|invalid'
sudo last -a | head -30
sudo lastb | head -30                # intentos fallidos
sudo grep -iE 'error|segfault|OOM|killed process' /var/log/syslog /var/log/kern.log | tail -50
sudo find / -newermt '2026-01-01' -type f 2>/dev/null | head -50
sudo find / -mmin -60 -type f 2>/dev/null | head -50
sudo lsof -i -P -n
sudo ss -tunap
sudo ps auxf --forest
sudo crontab -l -u USER
```

## Red y firewall en respuesta

```sh
sudo ss -tanp state established
sudo tcpdump -i any -nn -w /root/incident.pcap
sudo nft list ruleset
sudo iptables -L -n -v
sudo cat /proc/net/tcp /proc/net/udp
```

## Tareas programadas y temporizadores

```sh
crontab -l
sudo crontab -l -u root
ls -la /etc/cron.d /etc/cron.daily /etc/cron.hourly /etc/cron.weekly
cat /etc/crontab
systemctl list-timers --all
systemd-run --on-calendar='daily' comando
```

## Copias, restauración y rsync

```sh
rsync -aAXv --exclude={"/dev/*","/proc/*","/sys/*","/tmp/*","/run/*","/mnt/*","/media/*","/lost+found"} / /mnt/backup/
rsync -avz --delete origen/ USER@HOST:/destino/
rsync -avz --partial --progress archivo USER@HOST:/tmp/
tar --numeric-owner -czpf backup.tgz /etc /home /var/log
dd if=/dev/sda of=/mnt/imagen.img bs=4M status=progress
dd if=/mnt/imagen.img of=/dev/sdb bs=4M status=progress
```

## Chroot y recuperación

```sh
sudo mount /dev/sda2 /mnt
sudo mount --bind /dev /mnt/dev
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys
sudo chroot /mnt
# dentro: passwd, grub-install, pacman -Syu, etc.
exit
sudo umount -R /mnt
```

## Hardening rápido (propio / laboratorio)

```sh
# SSH
sudo vim /etc/ssh/sshd_config
# PasswordAuthentication no
# PermitRootLogin no  (o prohibit-password)
# X11Forwarding no
# MaxAuthTries 3
sudo sshd -t && sudo systemctl restart sshd

# Firewall por defecto denegar
sudo ufw default deny incoming && sudo ufw default allow outgoing
sudo ufw allow 22/tcp && sudo ufw enable

# Actualizaciones automáticas (Debian/Kali)
sudo apt install unattended-upgrades && sudo dpkg-reconfigure unattended-upgrades
# Arch: habilitar systemd timer de pacman o usar cron nocturno

# Auditorías
sudo lynis audit system
sudo apt install bastille || true
sudo ausearch -m avc -ts recent 2>/dev/null
```

## ¿Para qué sirve cada comando?

### Discos, montajes y LVM

| Comando | Para qué sirve | Detalle |
|---|---|---|
| `lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT,UUID` | Árbol de dispositivos de bloque con tamaño, FS, montaje y UUID | Antes de formatear o montar |
| `df -hT` / `df -i` | Espacio libre por FS / **inodos** libres | `df -i` detecta «No space» aunque queden GB |
| `du -sh /var/* \| sort -rh` | Tamaño de cada subcarpeta ordenado descendente | Encontrar qué se come el disco |
| `findmnt` / `mount \| column -t` | Árbol de montajes / lista legible | Ver opciones (`ro`, `nosuid`, `noexec`) |
| `mount -o loop imagen.iso /mnt/iso` / `umount` | Monta una ISO como dispositivo de bucle / desmonta | Acceder a imágenes sin grabar |
| `fdisk -l` / `parted -l` / `gdisk -l` | Tablas de particiones MBR / GPT | `parted` también crea y redimensiona |
| `blkid` | UUID y tipo de cada partición | Copiar el UUID correcto a `/etc/fstab` o GRUB |
| `fsck -f -y /dev/sda1` | Comprueba y repara filesystem **desmontado** | ⚠️ Nunca en un FS montado |
| `badblocks -sv /dev/sdb` / `smartctl -a /dev/sda` | Busca sectores defectuosos / lee salud SMART del disco | Diagnóstico antes de perder datos |
| `pvs` / `vgs` / `lvs` | Volúmenes físicos / grupos / volúmenes lógicos LVM | Ver estructura LVM |
| `pvcreate` / `vgextend` / `lvextend -l +100%FREE` | Inicializa disco / añade al VG / agranda el LV a todo el espacio | Ampliar partición sin reiniciar |
| `resize2fs` / `xfs_growfs` | Agranda FS ext4 / XFS **después** de `lvextend` | Sin este paso el sistema no ve el espacio nuevo |
| `swapon --show` / `fallocate -l 2G /swapfile` + `mkswap` + `swapon` | Ver swap / crear y activar un archivo de swap | Evitar OOM en máquinas con poca RAM |
| `sysctl vm.swappiness=10` | Ajusta cuánto se usa swap | Bajo en servidores con suficiente RAM |

### Usuarios, permisos y auditoría local

| Comando / flag | Para qué sirve | Detalle |
|---|---|---|
| `cat /etc/passwd` / `/etc/group` / `/etc/shadow` | Cuentas, grupos y hashes (shadow requiere root) | `getent passwd USER` consulta también LDAP/NSS |
| `useradd -m -s /bin/bash` / `adduser` | Crea usuario con home y shell / asistente interactivo | `usermod -aG GROUP` añade a grupo sin borrar los demás |
| `usermod -s /sbin/nologin` | Quita la shell interactiva a una cuenta de servicio | Endurecimiento |
| `passwd -l` / `-u` / `chage -l` | Bloquea con `!` / desbloquea / muestra caducidad | `!` es seguro frente al bug sshole de Alpine |
| `last` / `lastb` / `lastlog` / `who` / `w` | Logins exitosos / fallidos / último de cada usuario / sesiones actuales | Triage y forense |
| `chmod 600` / `755` / `u=rwx,g=rx,o=` | Cambia permisos (octal o simbólico) | `600` para claves privadas, `755` para binarios |
| `chown USER:GROUP` / `umask 077` | Cambia dueño / permisos por defecto de archivos nuevos | `umask 077` → `600` en archivos, `700` en carpetas |
| `stat archivo` | Metadatos completos: permisos, dueño, inode, mtime/atime/ctime | **Forense:** cuándo se tocó un archivo |
| `lsattr` / `chattr +i` | Ve / pone el atributo **inmutable** (ni root puede borrar sin quitarlo) | Proteger `/etc/passwd`, `/etc/sudoers` |
| `getfacl` / `setfacl -m u:USER:rwx` | Lee / asigna ACLs finas por usuario o grupo | Permisos más granulares que `chmod` |
| `-perm -4000` / `-perm -2000` (find) | Localiza SUID / SGID | [[07-PRIVESC-LINUX/SUID SGID Capabilities]] |
| `-perm -o=w` (find) | Archivos/carpetas escribibles por cualquier usuario | Vector de escalada o pivoting |
| `getcap -r /` | Lista **capabilities** de Linux por todo el sistema | `cap_setuid=ep` en `python3` = root |
| `sudo -l` / `grep NOPASSWD /etc/sudoers*` | Reglas sudo del usuario / reglas sin contraseña | [[07-PRIVESC-LINUX/Sudo Misconfigurations]] |
| `crontab -l` / `/etc/cron*` / `systemctl list-timers` | Tareas programadas de usuario / del sistema / timers | [[07-PRIVESC-LINUX/Cron PATH Wildcards]] |

### Procesos, systemd, logs y recuperación

| Comando | Para qué sirve | Detalle |
|---|---|---|
| `ps -eo ... --sort=-pcpu` | Procesos ordenados por CPU o memoria | `ps auxf` muestra el árbol padre→hijo |
| `pgrep -af 'patrón'` | Encuentra PIDs por línea de comando | Antes de `kill` o `strace` |
| `lsof -p PID` / `ls -la /proc/PID/fd/` | Archivos, sockets y pipes abiertos por un proceso | Ver qué está leyendo/escribiendo |
| `readlink -f /proc/PID/exe` | Ruta real del binario ejecutado (aunque se haya borrado) | **Forense:** binario eliminado aún en memoria |
| `/proc/PID/status` / `cmdline` / `environ` | Estado y privilegios / argumentos / variables de entorno | `environ` suele contener tokens y contraseñas |
| `strace -f -e trace=file,network -p PID` | Traza syscalls de archivos y red de un proceso en vivo | Ver qué archivos toca un binario sospechoso |
| `systemctl list-units --failed` / `cat` / `show` | Unidades fallidas / definición / propiedades (`ExecStart`, `User`) | Auditar servicios |
| `systemctl edit SERVICIO` | Crea override sin modificar el unit del paquete | Persiste tras actualizaciones |
| `systemd-analyze security SERVICIO` | Puntuación de endurecimiento de un servicio | Ver qué protecciones faltan (`ProtectSystem`, `NoNewPrivileges`) |
| `journalctl -u X --since today -o json \| jq .` | Logs en JSON para procesar | Correlacionar eventos |
| `journalctl _PID=PID` / `-k` | Logs de un PID / mensajes del kernel | Investigar un proceso o fallo de driver |
| `grep -iE 'Failed password\|Accepted password\|sudo:' /var/log/auth.log` | Intento y éxito de autenticación y uso de sudo | Detectar sshole/SSHole o fuerza bruta |
| `find / -newermt '2026-01-01' -type f` / `-mmin -60` | Archivos modificados desde una fecha / en la última hora | Timeline de incidente |
| `rsync -aAXv --exclude=... / /mnt/backup/` | Copia completa preservando atributos, ACLs y xattrs | Backup del sistema en vivo |
| `tar --numeric-owner -czpf backup.tgz /etc /home` | Backup con dueños numéricos (UUIDs intactos al restaurar) | Traslado entre máquinas |
| `dd if=/dev/sda of=/mnt/imagen.img bs=4M status=progress` | Imagen bit a bit de un disco | **Cadena de custodia:** calcular `sha256sum` después |
| `mount --bind /dev\|/proc\|/sys /mnt/...` + `chroot /mnt` | Prepara y entra en un sistema montado para repararlo | Recuperar GRUB, contraseña root, paquetes rotos |
| `ufw default deny incoming` / `allow 22/tcp` / `enable` | Firewall denegar por defecto + permitir SSH | Primer paso de hardening |
| `lynis audit system` | Auditoría automatizada de seguridad Linux | Checklist con recomendaciones |

Ver [[24-COMANDS/01 - Kali Linux Esencial|Kali Linux Esencial]], [[25-SERVICIOS-VULNERABLES/07 - Laboratorios y Verificacion|Laboratorios y Verificación]].
