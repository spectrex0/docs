---
tags: [setup, networking, vpn, tailscale, wireguard]
created: 2026-12-14
---
# Acceso remoto seguro (Tailscale, WireGuard, túneles)

> [!abstract] Entrar a tu homelab desde fuera sin abrir puertos al mundo

## Comparativa

| Opción | Ventaja | Contra |
|---|---|---|
| **Tailscale** | Cero configuración, NAT traversal, ACLs | Depende de su coordinador (aunque el tráfico es P2P) |
| **WireGuard** | Simple, rápido, control total | Necesitas abrir un puerto o un servidor público |
| **Cloudflare Tunnel** | Sin puertos abiertos, HTTPS público opcional | Depende de Cloudflare |
| SSH tunnel | Puedes con un VPS | Manual |

## 1. Tailscale (recomendado para empezar)

```sh
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
tailscale status
tailscale ip -4         # 100.x.y.z
```

Allí donde instales Tailscale (PC, tablet, VPS, otro server) se ven entre sí como si estuvieran en la misma LAN. En Android hay app oficial.

- Deshabilita el key expiry de tus servidores (o revisa cada 90 días)
- ACLs en el panel para limitar quién ve qué
- `tailscale serve` / `funnel` para publicar HTTP interno sin abrir puertos

## 2. WireGuard (control total)

Servidor (VPS con IP pública):

```sh
sudo apt install wireguard
wg genkey | tee server.key | wg pubkey > server.pub
```

`/etc/wireguard/wg0.conf`:

```ini
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = SERVER_PRIVATE

[Peer]
# cliente tokyo
PublicKey = CLIENT_PUBLIC
AllowedIPs = 10.8.0.2/32
```

Cliente:

```ini
[Interface]
Address = 10.8.0.2/24
PrivateKey = CLIENT_PRIVATE

[Peer]
PublicKey = SERVER_PUBLIC
Endpoint = IP_PUBLICA:51820
AllowedIPs = 10.8.0.0/24, 192.168.1.0/24   # solo la red del homelab
PersistentKeepalive = 25
```

```sh
sudo wg-quick up wg0     # servidor y cliente
sudo wg show
```

`AllowedIPs = 0.0.0.0/0` manda todo el tráfico por el VPN (salir a internet por el servidor). Con la red del homelab solo, accedes a tus servicios internos.

Abre solo `51820/udp` en el firewall del VPS.

## 3. Cloudflare Tunnel (sin abrir puertos, con HTTPS público o privado)

```sh
cloudflared tunnel login
cloudflared tunnel create homelab
cloudflared tunnel route dns homelab panel.midominio.com
```

`~/.cloudflared/config.yml`:

```yaml
tunnel: homelab
credentials-file: /home/tokyo/.cloudflared/ID.json
ingress:
  - hostname: panel.midominio.com
    service: http://localhost:8081
  - service: http_status:404
```

```sh
cloudflared tunnel run homelab
```

- Modo público: cualquiera con la URL llega → pon auth en la app o Cloudflare Access.
- Modo privado con **Cloudflare Access**: solo tu email/dispositivo.

## 4. Túnel SSH rápido (para pasar un archivo)

```sh
# desde tu PC con el servicio local en 8000
ssh -R 80:localhost:8000 nokey@localhost.run
# te da una URL https pública temporal
```

O `ssh -L 8081:localhost:8081 user@tu-vps` para traer un puerto remoto a local.

## 5. Buenas prácticas

- No expongas SSH (22) al mundo: usa VPN o Cloudflare Access.
- `fail2ban` + clave SSH + sin password (ver [[16-SETUP-Y-SERVICIOS/01 - Servidor Linux desde Cero]])
- Usa zonas separadas: IoT, invitados, servidores.
- Revisa `tailscale status` / `wg show` cuando algo no conecte y reinicia el servicio.
- Documenta IPs y nombres en /etc/hosts o tu propio DNS.
