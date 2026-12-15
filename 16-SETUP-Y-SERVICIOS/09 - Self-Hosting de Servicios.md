---
tags: [setup, self-hosting, servicios, homelab]
created: 2026-12-14
---
# Self-hosting: qué montar y qué corre en cada hierro

> [!abstract] Un catálogo honesto de servicios propios y sus requisitos

## Regla de hardware

```text
2 GB RAM, 32 bits   → panel ligero, MQTT, DNS, notas, bots pequeños
4-8 GB, 64 bits     → casi todo: Jellyfin, Nextcloud, Home Assistant
16 GB+ / GPU        → IA local, transcodificación, bases grandes
```

## Catálogo por utilidad

| Servicio | Qué es | RAM aprox |
|---|---|---|
| **Uptime Kuma** | Monitoreo con alertas | 150 MB |
| **Vaultwarden** | Gestor de contraseñas (Bitwarden) | 100 MB |
| **Mosquitto** | Broker MQTT | 20 MB |
| **Home Assistant** | Domótica | 400-800 MB |
| **Jellyfin** | Media server (necesita 64 bits) | 500 MB + transcode |
| **Navidrome** | Música (muy ligero, 32 bits OK) | 100 MB |
| **Immich** | Fotos con IA (pesado) | 1-2 GB |
| **Nextcloud** | Nube de archivos | 500 MB |
| **Gitea** | Git propio | 200 MB |
| **n8n** | Automatizaciones (Zapier propio) | 300-500 MB |
| **Uptime Kuma + Gotify** | Alertas push propias | 200 MB |
| **Syncthing** | Sync de archivos P2P | 100 MB |
| **AdGuard Home** | DNS/adblock (puerto 53) | 100 MB |
| **Code Server** | VS Code en el navegador | 500 MB |
| **Paperless-ngx** | Documentos escaneados con OCR | 1 GB |
| **Actual Budget** | Finanzas personales | 100 MB |
| **FreshRSS** | Lector RSS | 100 MB |

## Instalación genérica con Docker

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:1
    restart: unless-stopped
    ports: ["3001:3001"]
    volumes: ["./data:/app/data"]
```

```sh
docker compose up -d
```

Luego, reverse proxy con subdominio (ver [[16-SETUP-Y-SERVICIOS/03 - Reverse Proxy TLS y Dominios]]).

## Elegir bien

Pregúntate:
1. ¿Lo uso al menos una vez a la semana?
2. ¿El dato es importante? (si no, quizá la nube basta)
3. ¿Aguanta el hardware? (mira RAM y disco)
4. ¿Se mantiene? (proyecto vivo, releases, actualizaciones)
5. ¿Backup y restauración sencilla? (un dump de carpeta + BD)

## Seguridad de tu self-hosting

- Nunca expongas admin panels a internet sin TLS + auth + rate limit.
- Actualiza: `docker compose pull && docker compose up -d`.
- Usa **Tailscale/WireGuard** para acceso privado (ver [[16-SETUP-Y-SERVICIOS/10 - Acceso Remoto Seguro]]).
- Cada servicio con usuario propio y contraseñas únicas.
- Backups automáticos de los volúmenes (ver [[16-SETUP-Y-SERVICIOS/04 - Backups 3-2-1 y Recuperacion]]).

## Caso tablet 32 bits (tu homelab)

Lo que corre bien en armv7/2GB:
- Broker MQTT (Alpine: `apk add mosquitto`)
- Servidor de archivos / media propio
- Bot de Telegram, scripts Python
- DNS/adblock local (si puedes usar el puerto 53)
- Panel de control y notas

Lo que no: Jellyfin, Immich, Nextcloud completo, IA local.
