---
tags: [pentest, laboratorio, seguridad, aislamiento, vm]
---

# Safe Lab Setup

Cómo montar un laboratorio **aislado** para practicar todo el vault sin afectar tu LAN real ni exponer servicios vulnerables a Internet.

## Reglas de oro

1. **Nunca** reenvíes puertos de una VM vulnerable a `0.0.0.0` ni a tu router.
2. **Nunca** ejecutes un PoC desconocido en tu máquina principal ni en un host con datos reales.
3. **Snapshot antes de cada exploit inestable** (EternalBlue, BlueKeep, SMBGhost, kernel).
4. Red **interna/aislada** (`intnet`, `--network internal`, `host-only` sin NAT).
5. Si necesitas Internet para `apt`/`pip`, hazlo en un momento controlado y luego **desconecta la red**.

## VirtualBox (red aislada)

```sh
# Para qué sirve: crear VM con solo red interna (sin NAT, sin acceso a LAN/Internet)
VBoxManage modifyvm "TARGET" --nic1 intnet --intnet1 lab-net
VBoxManage modifyvm "KALI" --nic1 intnet --intnet1 lab-net
# Si necesitas que Kali salga a Internet pero el target NO:
VBoxManage modifyvm "KALI" --nic1 nat --nic2 intnet --intnet2 lab-net
VBoxManage modifyvm "TARGET" --nic1 intnet --intnet1 lab-net
# Instantáneas: para qué sirven → volver al estado limpio tras un exploit
VBoxManage snapshot "TARGET" take "limpio" --description "antes de explotar"
VBoxManage snapshot "TARGET" restore "limpio"
```

## QEMU / KVM + libvirt

```sh
# Para qué sirve: definir una red aislada (sin <forward>) y listar/arrancar VMs
virsh net-list --all
virsh net-define lab-net.xml        # <network><name>lab-net</name><bridge name='virbr10'/></network>
virsh net-start lab-net
virsh list --all
virsh start TARGET
virsh snapshot-create-as TARGET limpio --description "antes de explotar"
virsh snapshot-revert TARGET limpio
```

## Docker (red interna)

```sh
# Para qué sirve: red sin salida a Internet; los contenedores solo se ven entre sí
docker network create --internal lab-net
docker run -d --name target --network lab-net alpine:3.24 \
  sh -c "apk add --no-cache openssh-server && ssh-keygen -A && /usr/sbin/sshd -D"
docker run -it --rm --network lab-net kali-tools:latest bash
# Para qué sirve: abrir un puerto SOLO en loopback de tu máquina (no en la LAN)
docker run -d --name target -p 127.0.0.1:2222:22 --network lab-net alpine:3.24 ...
docker compose down -v               # baja y borra volúmenes (reset total)
```

## Laboratorios recomendados

| Laboratorio | Para qué sirve | Observación |
|---|---|---|
| **Metasploitable 2 / 3** | Servicios clásicos (vsftpd 2.3.4, Samba 3.0.20, VNC 4.1.1, distcc, Tomcat) | VM vieja: **solo red interna**, nunca con NAT |
| **DVWA / OWASP Juice Shop / WebGoat** | Web: SQLi, XSS, LFI, SSRF, JWT, auth | Docker local |
| **GOAD** | Active Directory completo (DC, ACLs, AD CS, Kerberos) | Vagrant + VirtualBox, consume RAM |
| **DetectionLab / Security Onion** | Blue team, detección, logs, Sigma | Para complementar [[20-MALWARE-DFIR/02 - DFIR Triage y Respuesta\|DFIR]] |
| **HackTheBox / TryHackMe / VulnHub** | Cajas reales con VPN aislada del provider | Usa **solo** la IP asignada |
| **pwn.college / ROP Emporium / how2heap** | Pwn y fuzzing en contenedores | [[19-EXPLOIT-DEV/01 - Binary Exploitation y Fuzzing]] |

## Verificación de aislamiento

```sh
# Para qué sirve: comprobar que NO hay ruta hacia tu gateway ni a 8.8.8.8 desde el target
ip route
ping -c 2 8.8.8.8        # debe fallar
curl -I --max-time 3 https://example.com   # debe fallar
ss -tulpn                # solo los servicios del lab
```

## Higiene del host anfitrión

```sh
# Para qué sirve: evitar infecciones o fugas desde el lab
sudo systemctl disable --now ssh         # si no lo usas
sudo ufw enable && sudo ufw status
# Desactiva compartir carpetas entre host y VM vulnerable (VirtualBox Shared Folders)
# Guarda copia de las VMs e instantáneas fuera del disco del laboratorio
```

Ver [[14-RESOURCES/Secrets Hygiene|Secrets Hygiene]], [[00-INDEX/SCOPE-Y-AUTORIZACION|Scope y Autorización]] y [[25-SERVICIOS-VULNERABLES/07 - Laboratorios y Verificacion|Laboratorios y Verificación]].
