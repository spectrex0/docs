---
tags: [setup, networking, dns, tls, proxy]
created: 2026-12-14
---
# Reverse proxy, TLS y dominios

> [!abstract] Tu dominio apuntando a tus servicios con HTTPS automático

## 1. DNS primero

En tu proveedor (Cloudflare, Namecheap, Route53...):

| Tipo | Nombre | Valor | Para qué |
|---|---|---|---|
| A | `@` | IP del servidor | dominio raíz |
| A | `app` | IP del servidor | app.midominio.com |
| AAAA | `@` | IPv6 (si aplica) | dual stack |
| CNAME | `www` | `midominio.com` | alias |
| TXT | `@` | registros SPF/DKIM | correo |

Comprobar propagación:

```sh
dig +short midominio.com
dig +short app.midominio.com
nslookup app.midominio.com
```

TTL bajo (300) mientras pruebas; súbelo cuando esté estable.

## 2. Caddy: la vía fácil (HTTPS automático)

`/etc/caddy/Caddyfile`:

```text
midominio.com {
    reverse_proxy localhost:3000
}

files.midominio.com {
    root * /srv/archivos
    file_server browse
}

panel.midominio.com {
    reverse_proxy localhost:8081
}

api.midominio.com {
    reverse_proxy /ws/* localhost:3001    # websocket
    reverse_proxy localhost:3001
}
```

```sh
sudo systemctl reload caddy
journalctl -u caddy -f        # ver la emisión del certificado
```

Caddy detecta el dominio, pide el cert a Let's Encrypt y renueva solo.

## 3. Nginx + certbot (la clásica)

`/etc/nginx/sites-available/midominio`:

```nginx
server {
    listen 80;
    server_name midominio.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name midominio.com;

    # ssl_certificate ... (lo pone certbot)

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /ws/ {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

```sh
sudo ln -s /etc/nginx/sites-available/midominio /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d midominio.com -d app.midominio.com
sudo certbot renew --dry-run        # renovación automática
```

## 4. Cloudflare (proxy naranja)

- Activa el proxy (nube naranja) → oculta tu IP y da HTTPS al usuario, pero **el servidor necesita también su cert** salvo que uses "Full (strict)" con origen válido.
- Modo recomendado: **Full (Strict)** + cert de origen (certbot o Cloudflare Origin Certificate).
- Si usas "Flexible": el tráfico Cliente↔Cloudflare es HTTPS pero Cloudflare↔servidor es HTTP → bucles de redirección y falsa sensación de seguridad. Evítalo.
- Reglas útiles: Always Use HTTPS, caché para estáticos, WAF básico.

## 5. Subdominios múltiples en una sola máquina

```text
                                   ┌─ localhost:3000  (API)
https://panel.midominio.com ──┐    ├─ localhost:8081  (homelab)
https://files.midominio.com ──┼── proxy
https://app.midominio.com ────┘    └─ localhost:5173  (dev)
```

Un solo servidor con Caddy/Nginx puede enrutar por `Host` a todos tus servicios.

## 6. Depurar

```sh
curl -v https://midominio.com            # DNS + TCP + TLS + HTTP
openssl s_client -connect midominio.com:443 -servername midominio.com
curl -k https://IP                       # si el proxy habla, el DNS es el problema
ss -tulpn | grep -E ':80|:443'
sudo tail -f /var/log/nginx/error.log
```

Errores típicos:
- `502 Bad Gateway` → el servicio detrás está apagado o en otro puerto
- Certificado inválido → DNS no apunta a tu servidor o puerto 80 bloqueado
- Redirección infinita → proxy de Cloudflare "Flexible" + redirect del servidor

## 7. TLS a mano (lab / intranet)

```sh
openssl req -x509 -newkey rsa:4096 -sha256 -days 365 -nodes \
  -keyout key.pem -out cert.pem -subj "/CN=homelab.local"
```

Para LAN es más cómodo `mkcert` (CA local que tus dispositivos confían una vez).
