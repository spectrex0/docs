---
tags: [arch, pacman, aur, yay, paru, linux, comandos]
---

# 02 - Arch Linux y Pacman

Guía de comandos para **Arch Linux** (rolling release, `pacman`, AUR, systemd, Wayland/PipeWire). Válida también para derivadas como EndeavourOS, Manjaro, CachyOS y Garuda (con matices en repos y `mirrors`).

## Pacman: instalación y eliminación

```sh
sudo pacman -Syu                     # actualizar TODO (sin parcial upgrades)
sudo pacman -Sy                      # NO usar solo sin -Syu en Arch
sudo pacman -S paquete
sudo pacman -S --needed paquete1 paquete2
sudo pacman -S --noconfirm paquete
sudo pacman -Syyu                    # forzar refresco de listas + upgrade
sudo pacman -R paquete               # deja dependencias huérfanas
sudo pacman -Rs paquete              # quita dependencias no usadas
sudo pacman -Rns paquete             # + archivos de configuración
sudo pacman -Rdd paquete             # quitar sin comprobar dependencias (cuidado)
sudo pacman -U paquete.pkg.tar.zst   # instalar paquete local / downgrade
sudo pacman -U https://archive.archlinux.org/packages/.../x.pkg.tar.zst
```

## Pacman: consultas

```sh
pacman -Q                            # todos los paquetes instalados
pacman -Qe                           # instalados explícitamente
pacman -Qd                           # instalados como dependencia
pacman -Qn                           # de repos oficiales
pacman -Qm                           # de terceros / AUR
pacman -Qdt                          # huérfanos (orphans)
pacman -Qqdt | sudo pacman -Rns -    # limpiar huérfanos
pacman -Qi paquete                   # info detallada
pacman -Ql paquete                   # archivos del paquete
pacman -Qo /ruta/archivo             # qué paquete aporta el archivo
pacman -Qkk paquete                  # verificar integridad de archivos
pacman -F <archivo>                  # buscar en la BD de archivos (requiere pacman -Fy)
sudo pacman -Fy                      # actualizar files database
pacman -Ss <keyword>                 # buscar en repos
pacman -Sp --print-format '%n %s' paquete   # URL y tamaño de descarga
pactree paquete                      # árbol de dependencias
pactree -r paquete                   # quién depende de él
checkupdates                         # actualizaciones disponibles sin instalar (pacman-contrib)
```

## Limpieza y caché

```sh
sudo pacman -Sc                      # borrar paquetes viejos de /var/cache/pacman/pkg
sudo pacman -Scc                     # borrar TODA la caché (no recomendable)
sudo paccache -r                     # dejar 3 versiones (pacman-contrib)
sudo paccache -rk1                   # dejar 1 versión
sudo paccache -ruk0                  # borrar caché de paquetes desinstalados
sudo pacman -Qdtq | sudo pacman -Rns -
df -h /var/cache/pacman/pkg
```

## Keyring y bases de datos

```sh
sudo pacman-key --init
sudo pacman-key --populate archlinux
sudo pacman-key --refresh-keys
sudo pacman -Sy archlinux-keyring
sudo rm -rf /var/lib/pacman/sync/*
sudo pacman -Syy
# Error "signature is unknown trust" tras mucho tiempo sin actualizar:
sudo pacman -Sy archlinux-keyring && sudo pacman -Su
# Error "could not lock database":
sudo rm -f /var/lib/pacman/db.lck
```

## Mirrors (reflector / rankmirrors)

```sh
curl -s 'https://archlinux.org/mirrorlist/?country=ES&country=US&protocol=https&use_mirror_status=on' \
  | sed -e 's/^#Server/Server/' -e '/^#/d' | rankmirrors -n 6 - | sudo tee /etc/pacman.d/mirrorlist

sudo reflector --country Spain,France,Germany --latest 10 --sort rate --save /etc/pacman.d/mirrorlist
sudo reflector --verbose --latest 5 --sort rate --save /etc/pacman.d/mirrorlist
sudo pacman -Syy
```

## AUR: yay, paru y makepkg

```sh
# Instalar yay desde AUR (una vez)
git clone https://aur.archlinux.org/yay.git
cd yay && makepkg -si

yay -S paquete                       # busca en repos y AUR
yay -Sa paquete                      # solo AUR
yay -Ss <keyword>                    # buscar en AUR
yay -Qi paquete
yay -Y --devel --save                # actualizar paquetes -git
yay -Rns paquete
yay -Syu                             # actualiza repos + AUR
yay -Qtdq | yay -Rns -               # limpiar huérfanos
yay --clear-cache

# paru (alternativa)
paru -S paquete
paru -Syu
paru -Qta                            # paquetes AUR con actualización disponible

# makepkg a mano
git clone https://aur.archlinux.org/PAQUETE.git
cd PAQUETE
less PKGBUILD                        # REVISAR SIEMPRE el PKGBUILD antes de compilar
makepkg -sric                        # -s sincroniza deps, -r quita deps, -i instala, -c limpia
makepkg --printsrcinfo > .SRCINFO
nano .SRCINFO
```

## Archivos de configuración de pacman

```sh
sudo vim /etc/pacman.conf
# Opciones útiles:
# Color
# VerbosePkgLists
# ParallelDownloads = 5
# ILoveCandy
# [multilib] → Include = /etc/pacman.d/mirrorlist   (para Steam, Wine 32-bit, etc.)
sudo pacdiff                         # revisar .pacnew / .pacsave tras actualizar
find /etc -name '*.pacnew' -o -name '*.pacsave'
```

## systemd, arranque y kernel

```sh
systemctl status sshd
sudo systemctl enable --now sshd
sudo systemctl disable --now bluetooth
systemctl list-units --failed
systemd-analyze
systemd-analyze blame
systemd-analyze critical-chain
sudo journalctl -b -p err
sudo journalctl -u NetworkManager -f
sudo systemctl edit sshd             # drop-in /etc/systemd/system/sshd.service.d/override.conf

# Kernel y initramfs
uname -r
mkinitcpio -P
sudo mkinitcpio -p linux
sudo dracut-rebuild                  # si se usa dracut
ls /boot
sudo bootctl status                  # systemd-boot
sudo bootctl update
sudo grub-mkconfig -o /boot/grub/grub.cfg   # si se usa GRUB

# Parámetros del kernel
sudo sysctl -a | grep <key>
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-lab.conf
sudo sysctl --system
```

## Gráficos, Wayland, audio y Bluetooth

```sh
lspci -k | grep -A3 -E 'VGA|3D|Display'
sudo pacman -S nvidia nvidia-utils lib32-nvidia-utils nvidia-prime
sudo pacman -S mesa lib32-mesa vulkan-radeon lib32-vulkan-radeon
sudo pacman -S xorg-server xorg-xinit xf86-video-intel
sudo pacman -S sway waybar foot wofi
sudo pacman -S pipewire pipewire-pulse wireplumber
systemctl --user status pipewire pipewire-pulse wireplumber
pactl list short sinks
wpctl set-volume @DEFAULT_AUDIO_SINK@ 50%+
sudo pacman -S bluez bluez-utils
sudo systemctl enable --now bluetooth
bluetoothctl power on; bluetoothctl scan on
```

## Snapshots y rollback (Timeshift / Snapper / Btrfs)

```sh
sudo pacman -S timeshift rsync
sudo timeshift --create --comments "antes de actualizar"
sudo timeshift --list
sudo timeshift --restore

# Btrfs + snapper
sudo snapper -c root create --description "pre-upgrade"
snapper -c root list
sudo snapper -c root rollback <num>
# Arrancar en snapshot desde GRUB: 'btrfs' / 'Snapshots' en el menú
```

## Downgrade de un paquete

```sh
# Usando el Arch Linux Archive (ALA)
curl -s 'https://archive.archlinux.org/packages/n/nmap/' | grep -o 'nmap-[0-9][^"]*\.pkg\.tar\.zst' | sort -V | tail -20
sudo pacman -U https://archive.archlinux.org/packages/n/nmap/nmap-7.95-1-x86_64.pkg.tar.zst
# O con el helper 'downgrade' del AUR:
yay -S downgrade
downgrade nmap
```

## Instalación base desde live ISO (recordatorio)

```sh
timedatectl set-ntp true
lsblk -f
parted /dev/nvme0n1 --script mklabel gpt mkpart ESP fat32 1MiB 513MiB set 1 boot on mkpart primary ext4 513MiB 100%
mkfs.fat -F32 /dev/nvme0n1p1
mkfs.ext4 /dev/nvme0n1p2
mount /dev/nvme0n1p2 /mnt
mount --mkdir /dev/nvme0n1p1 /mnt/boot
pacstrap -K /mnt base linux linux-firmware nano networkmanager
genfstab -U /mnt >> /mnt/etc/fstab
arch-chroot /mnt
ln -sf /usr/share/zoneinfo/America/Santo_Domingo /etc/localtime
hwclock --systohc
echo 'LANG=en_US.UTF-8' > /etc/locale.conf
echo 'KEYMAP=es' > /etc/vconsole.conf
echo 'kali-lab' > /etc/hostname
passwd
bootctl install
cat > /boot/loader/entries/arch.conf <<'EOF'
title   Arch Linux
linux   /vmlinuz-linux
initrd  /initramfs-linux.img
options root=UUID=REDACTED rw
EOF
systemctl enable NetworkManager
exit
umount -R /mnt
reboot
```

## Solución de problemas típicos

| Síntoma | Comando / solución |
|---|---|
| `failed to synchronize all databases (unable to lock database)` | `sudo rm -f /var/lib/pacman/db.lck` |
| `PGP signature ... unknown trust` | `sudo pacman -Sy archlinux-keyring && sudo pacman-key --refresh-keys` |
| Pantalla negra tras upgrade NVIDIA | `Ctrl+Alt+F3`, `sudo pacman -Syu nvidia`, regenerar initramfs |
| Wi-Fi no aparece | `sudo pacman -S linux-firmware iwd`, `systemctl enable --now iwd` |
| Sonido ausente | `systemctl --user restart pipewire pipewire-pulse wireplumber` |
| `pacman -Syu` falla a media actualización | **No reinicies**; `sudo pacman --sync --refresh --sysupgrade` y `sudo pacman -Qkk` |
| Configuración `.pacnew` | `sudo pacdiff` |

## ¿Para qué sirve cada comando?

### Pacman: instalación, eliminación y consultas

| Comando / flag | Para qué sirve | Cuándo usarlo / detalle |
|---|---|---|
| `pacman -Syu` | Sincroniza la BD de repos (`-Sy`) y actualiza todo el sistema (`-u`) | **Regla de oro en Arch:** nunca `-Sy` a secas (provoca *partial upgrade*), siempre `-Syu` |
| `pacman -S paquete` | Instala un paquete desde los repos configurados | `--needed` no reinstala si ya está a la última; `--noconfirm` no pide confirmación |
| `pacman -Syyu` | Fuerza descarga completa de las listas (`-Syy`) y actualiza | Tras cambiar de mirror o si la BD local está desfasada |
| `pacman -R paquete` | Elimina el paquete, deja dependencias y configs | Para retirar solo el binario conservando ajustes |
| `pacman -Rs paquete` | Elimina también dependencias que ya nadie usa (`-s` = recursive) | Limpieza al desinstalar una app grande |
| `pacman -Rns paquete` | Además borra archivos de configuración (`-n` = nosave) | Limpieza total |
| `pacman -Rdd paquete` | Fuerza la eliminación sin comprobar dependencias | **Peligroso:** solo para reparar un árbol roto |
| `pacman -U archivo.pkg.tar.zst` | Instala un paquete local o una versión antigua de ALA | Base del *downgrade* y de `makepkg` |
| `pacman -Q` | Lista todos los paquetes instalados | `-Qe` explícitos, `-Qd` dependencias, `-Qn` oficiales, `-Qm` AUR/terceros |
| `pacman -Qdt` | Muestra paquetes **huérfanos** (ya no requeridos por nada) | `pacman -Qdtq \| sudo pacman -Rns -` para limpiarlos |
| `pacman -Qi paquete` | Información completa: versión, depends, optdepends, Fecha | Antes de instalar o auditar un paquete |
| `pacman -Ql paquete` | Lista de archivos instalados por el paquete | Saber qué scripts/configs aporta |
| `pacman -Qo /ruta/archivo` | Indica **qué paquete** posee ese archivo | Identificar el dueño de un binario o config |
| `pacman -Qkk paquete` | Verifica integridad de los archivos instalados | Detectar archivos modificados o corruptos tras un fallo |
| `pacman -F <archivo>` / `-Fy` | Busca en la base de datos de **contenidos** de todos los paquetes | `-Fy` descarga/actualiza esa BD antes de buscar |
| `pacman -Ss <kw>` | Busca paquetes en los repos | No instala; equivalente a `apt search` |
| `pacman -Sp --print-format` | Muestra URL y tamaño de descarga sin instalar | Verificar desde qué mirror baja |
| `pactree paquete` / `pactree -r` | Árbol de dependencias / quién depende del paquete | Calcular impacto antes de `pacman -R` |
| `checkupdates` | Lista actualizaciones pendientes **sin instalarlas** | Comprobación segura en producción |
| `pacman -Sc` / `-Scc` | Limpia caché de `/var/cache/pacman/pkg`: solo versiones viejas (`-Sc`) o todo (`-Scc`) | Liberar espacio; `-Scc` impide downgrades |
| `paccache -r` / `-rk1` / `-ruk0` | Deja 3 versiones / 1 versión / borra caché de paquetes ya desinstalados | Limpieza fina sin perder la última versión |
| `pacman-key --init` / `--populate archlinux` | Crea el llavero local / importa las claves oficiales de Arch | Primer arranque o reparación de confianza |
| `pacman-key --refresh-keys` | Refresca claves desde servidores PGP | Corregir `signature is unknown trust` |
| `pacman -Sy archlinux-keyring` | Actualiza el paquete de claves antes del resto | **Primero** que `--refresh-keys` tras meses sin actualizar |
| `rm -rf /var/lib/pacman/sync/*` + `pacman -Syy` | Reconstruye la BD de repos desde cero | Cuando la lista local está corrupta |
| `rm -f /var/lib/pacman/db.lck` | Borra el archivo de bloqueo del lock | Solo si no hay otro `pacman` en ejecución (`ps aux \| grep pacman`) |
| `rankmirrors -n 6 -` | Prueba la latencia de los mirrors y elige los 6 más rápidos | Con la salida del generador de mirrorlist de archlinux.org |
| `reflector --country ... --sort rate --save` | Actualiza `/etc/pacman.d/mirrorlist` con los mirrors más rápidos del país | Antes de una instalación grande o si las descargas son lentas |
| `pacdiff` | Revisa interactivamente archivos `.pacnew`/`.pacsave` tras actualizar | **Imprescindible** después de `pacman -Syu` para no perder configuración nueva |

### AUR y compilación

| Comando | Para qué sirve | Detalle |
|---|---|---|
| `git clone https://aur.archlinux.org/yay.git` + `makepkg -si` | Instala el helper `yay` desde el AUR | Primera vez en una Arch recién instalada |
| `makepkg -sric` | Compila el `PKGBUILD`: `-s` instala deps, `-r` las quita tras, `-i` instala, `-c` limpia build | **Lee siempre `less PKGBUILD` antes**: el AUR ejecuta código como tu usuario |
| `makepkg --printsrcinfo > .SRCINFO` | Genera metadatos para publicar un paquete en AUR | Al mantener tu propio PKGBUILD |
| `yay -S` / `-Sa` / `-Ss` | Instala (repos+AUR) / solo AUR / busca en AUR | Helper más popular |
| `yay -Syu` | Actualiza paquetes oficiales **y** del AUR | Mantener el sistema al día |
| `yay -Y --devel --save` | Incluye paquetes `-git`/-svn en las actualizaciones | Si usas paquetes de desarrollo continuo |
| `yay -Qtdq \| yay -Rns -` | Elimina dependencias huérfanas del AUR | Limpieza |
| `yay --clear-cache` | Borra caché de construcción del AUR | Liberar disco en `~/.cache/yay` |
| `paru -S` / `-Syu` / `-Qta` | Alternativa a `yay` en Rust; `-Qta` lista AUR con update | Mismo flujo, otra interfaz |

### systemd, kernel, gráficos, audio y snapshots

| Comando | Para qué sirve | Detalle |
|---|---|---|
| `systemctl list-units --failed` | Muestra unidades que fallaron al arrancar | Primer diagnóstico tras un boot roto |
| `systemd-analyze` / `blame` / `critical-chain` | Tiempo total de arranque / qué servicio tarda más / cadena crítica | Optimizar boot lento |
| `journalctl -b -p err` | Errores del arranque actual | Detectar fallos de drivers o servicios |
| `systemctl edit sshd` | Crea un *drop-in* (`override.conf`) sin tocar el unit del paquete | Persiste tras actualizaciones, evita `.pacnew` |
| `uname -r` | Versión exacta del kernel cargado | Comparar con fixes de CVEs |
| `mkinitcpio -P` / `-p linux` | Regenera **todas** / una imagen initramfs | Tras instalar un kernel o añadir hooks (p. ej. `encrypt`, `btrfs`) |
| `dracut-rebuild` | Regenera initramfs si usas dracut | Alternativa a mkinitcpio |
| `bootctl status` / `bootctl update` | Estado y actualización del gestor **systemd-boot** | Ver entradas de arranque y si hay nueva versión |
| `grub-mkconfig -o /boot/grub/grub.cfg` | Regenera el menú GRUB | Tras instalar otro kernel o cambiar `root=UUID` |
| `sysctl -a` / `tee /etc/sysctl.d/99-lab.conf` / `sysctl --system` | Ver / persistir / aplicar parámetros del kernel | `net.ipv4.ip_forward=1` para laboratorio/pivoting |
| `lspci -k \| grep -A3 -E 'VGA\|3D\|Display'` | Identifica GPU y módulo kernel en uso | Elegir driver NVIDIA/AMD/Intel |
| `pacman -S nvidia ...` / `mesa ...` | Driver propietario NVIDIA / stack libre Mesa | `nvidia-prime` para cambiar GPU en portátiles |
| `pacman -S sway waybar foot wofi` | Compositor Wayland + barra + terminal + launcher | Entorno minimalista en Wayland |
| `pacman -S pipewire pipewire-pulse wireplumber` | Stack de audio moderno | Reemplaza a PulseAudio |
| `pactl list short sinks` / `wpctl set-volume` | Lista salidas de audio / sube volumen 5% | Diagnóstico y control de audio |
| `bluetoothctl power on; scan on` | Enciende y escanea Bluetooth | Emparejar teclado/auriculares |
| `timeshift --create/--list/--restore` | Crea, lista y restaura snapshots del sistema | **Antes de un `pacman -Syu` grande** |
| `snapper -c root create / list / rollback` | Snapshots Btrfs + rollback al arrancar | Recuperación rápida en subvolúmenes Btrfs |
| `curl .../archive.archlinux.org/packages/...` + `pacman -U` | Busca e instala una versión antigua desde el Arch Linux Archive | Downgrade tras un update que rompió algo |
| `downgrade nmap` (AUR) | Automatiza la búsqueda e instalación de versiones antiguas | Alternativa interactiva al ALA manual |

### Instalación desde ISO (qué hace cada paso)

| Comando | Para qué sirve |
|---|---|
| `timedatectl set-ntp true` | Sincroniza el reloj antes de HTTPS/GTK |
| `parted --script mklabel gpt mkpart ...` | Crea tabla GPT + partición EFI (512 MiB) y root |
| `mkfs.fat -F32` / `mkfs.ext4` | Formatea EFI (FAT32) y root (ext4) |
| `mount` / `mount --mkdir` | Monta root en `/mnt` y EFI en `/mnt/boot` |
| `pacstrap -K /mnt base linux linux-firmware nano networkmanager` | Instala el sistema base + kernel + firmware + red dentro de `/mnt` |
| `genfstab -U /mnt >> /mnt/etc/fstab` | Genera `/etc/fstab` usando UUID (`-U`) |
| `arch-chroot /mnt` | Entra al sistema recién instalado como si ya arrancara |
| `ln -sf /usr/share/zoneinfo/... /etc/localtime` + `hwclock --systohc` | Fija zona horaria y sincroniza reloj hardware |
| `echo LANG=... > /etc/locale.conf` / `KEYMAP=es` | Configura idioma y teclado en consola |
| `passwd` | Establece contraseña de root |
| `bootctl install` | Instala systemd-boot en la partición EFI |
| `/boot/loader/entries/arch.conf` | Entrada de arranque con `root=UUID=... rw` |
| `systemctl enable NetworkManager` | Activa red automáticamente al arrancar |
| `exit; umount -R /mnt; reboot` | Sale del chroot, desmonta y reinicia |

Ver [[24-COMANDS/01 - Kali Linux Esencial|Kali Linux Esencial]] y [[24-COMANDS/06 - Administracion Linux y Forense|Administración Linux]].
