---
tags: [setup, linux, vps, devops]
created: 2026-12-14
---
# Servidor Linux desde cero (VPS)

> [!abstract] De un VPS recién comprado a uno listo para desplegar
> Asume Ubuntu/Debian. Cada bloque es copiable y explicado.

## 1. Primer acceso

```sh
ssh root@IP
adduser tokyo                      # crea usuario con home
usermod -aG sudo tokyo
ssh-copy-id tokyo@IP                # desde tu PC, copia tu clave pública
ssh tokyo@IP                       # a partir de aquí entra con tu usuario
```

## 2. Endurecer SSH

```sh
sudo nano /etc/ssh/sshd_config
```

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
```

```sh
sudo systemctl restart ssh
```

> Antes de cerrar la sesión root, prueba en **otra** terminal que tu usuario entra con clave. Si algo falla tienes la principal abierta.

## 3. Firewall (ufw)

```sh
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80,443/tcp
sudo ufw enable
sudo ufw status verbose
```

Abre solo lo que necesites. Servicios internos (Mongo, Redis, panel admin) **no** se exponen: van detrás del proxy o por túnel.

## 4. Actualizaciones automáticas de seguridad

```sh
sudo apt update && sudo apt upgrade -y
sudo apt install unattended-upgrades fail2ban
sudo dpkg-reconfigure -plow unattended-upgrades
sudo systemctl enable --now fail2ban
```

## 5. Swap (importante en VPS de 1-2 GB)

```sh
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h
```

## 6. Utilidades base

```sh
sudo apt install -y git curl wget htop tmux jq unzip ripgrep
sudo timedatectl set-timezone America/Santo_Domingo   # tu zona
```

## 7. Docker

```sh
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
newgrp docker                   # o cierra sesión y vuelve
docker run --rm hello-world
```

## 8. Reverse proxy + HTTPS (Caddy)

```sh
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update && sudo apt install -y caddy
```

`/etc/caddy/Caddyfile`:

```text
midominio.com {
    reverse_proxy localhost:3000
}
```

```sh
sudo systemctl reload caddy
```

Caddy pide solo el certificado TLS (Let's Encrypt) si el DNS apunta a tu IP.

## 9. Checklist final

- [ ] Entro con usuario (no root) y clave SSH
- [ ] `sudo ufw status` activo y mínimo
- [ ] `fail2ban-client status sshd` funcionando
- [ ] Actualizaciones automáticas activas
- [ ] Swap si RAM < 2 GB
- [ ] Docker funciona sin sudo
- [ ] `https://midominio.com` responde con TLS válido
- [ ] Backups configurados (ver [[16-SETUP-Y-SERVICIOS/04 - Backups 3-2-1 y Recuperacion]])

Ver también: [[15-BACKEND-FRONTEND/10 - Despliegue y DevOps]] y [[15-BACKEND-FRONTEND/18 - CICD y Entornos]].
