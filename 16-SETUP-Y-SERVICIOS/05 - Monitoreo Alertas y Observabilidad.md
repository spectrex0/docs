---
tags: [setup, monitoring, observabilidad, devops]
created: 2026-12-14
---
# Monitoreo, alertas y observabilidad

> [!abstract] Enterarte tú antes que el usuario

## Las tres preguntas

```text
¿Está vivo?      → uptime / healthchecks
¿Está sano?      → métricas (CPU, RAM, latencia, errores)
¿Por qué falló?  → logs / trazas
```

## 1. Uptime y disponibilidad

- **Uptime Kuma** (self-hosted, docker): monitores HTTP/TCP/ping, alertas a Telegram/Discord/email.
- **healthchecks.io** (o cronitor): los cron/backups hacen ping al terminar; si un job no ping en X tiempo, te avisa. Perfecto para backups y tareas programadas.
- Un `/health` propio en tu API:

```ts
app.get('/health', () => ({ ok: true, ts: Date.now() }))
```

```sh
curl -s localhost:3000/health
```

## 2. Métricas

**Node Exporter + Prometheus + Grafana** (lo clásico):

```yaml
# compose
services:
  node-exporter: { image: prom/node-exporter, ports: ["9100:9100"] }
  prometheus: { image: prom/prometheus, ports: ["9090:9090"] }
  grafana: { image: grafana/grafana, ports: ["3001:3000"] }
```

Alternativa minimalista si tu servidor es pequeño:
- **Netdata** (`docker run -d -p 19999:19999 netdata/netdata`) → dashboard completo al instante.
- **Glances**, `htop`, `vmstat`, `iostat`, `dstat` para mirar a mano.

Métricas que importan: CPU load (1/5/15), RAM disponible, swap usado, disco libre (alerta < 15%), latencia p95, tasa de errores 5xx, tamaño de la BD.

## 3. Logs

- Centraliza con `journalctl` en Linux:

```sh
journalctl -u miapi -f
journalctl --since "1 hour ago" -p err
```

- Apps: logs estructurados JSON (`pino`, `winston`, `bunyan`) con `request-id`.
- Rotación para no llenar el disco:

```text
/var/log/miapi.log {
  daily
  rotate 14
  compress
  missingok
  notifempty
}
```

- Centralizado: **Loki + Grafana**, ELK (más pesado), o simplemente `docker logs` + rotación.

## 4. Errores de aplicación (traza)

- **Sentry** (cloud o self-hosted): te avisa con stack trace, request, usuario, release.
- Alternativas: GlitchTip (self-hosted compatible Sentry), Bugsink.
- Regla: cada error 5xx real debería generar un evento, agrupado por firma.

## 5. Alertas que valen (y las que no)

Vale: disco casi lleno, servicio caído, backup no ejecutado, error rate > 5%, latencia p95 > 2s, certificado TLS < 14 días.

No vale: "CPU al 80% un segundo" (fatiga de alertas). Usa umbrales sostenidos y ventanas.

Canales: Telegram bot (más fácil), Discord webhook, email (SMTP), SMS para lo crítico.

```sh
curl -s -X POST "https://api.telegram.org/bot$TOKEN/sendMessage" \
  -d chat_id="$CHAT" -d text="🔴 API caída en prod"
```

## 6. Dashboards

- Grafana importa dashboards listos (Node Exporter Full: id 1860).
- No diseñes dashboards antes de tener preguntas: "¿qué quiero saber cuando algo va mal?"
- En el homelab tablet: usa `/api/stats` que ya expone CPU/RAM/disco/batería.

## 7. Checklist mínimo para cualquier servicio

- [ ] `/health` endpoint
- [ ] Monitor de uptime con alerta externa (no desde la misma máquina)
- [ ] Logs con rotación y request-id
- [ ] Errores centralizados (Sentry/GlitchTip)
- [ ] Backup monitoreado con dead-man's switch
- [ ] Alerta de disco y de certificado TLS
- [ ] Grafana/Netdata para mirar tendencias
