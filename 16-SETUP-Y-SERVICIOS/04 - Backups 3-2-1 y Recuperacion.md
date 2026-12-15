---
tags: [setup, backups, devops, disaster-recovery]
created: 2026-12-14
---
# Backups 3-2-1 y recuperación

> [!abstract] Un backup que no se ha restaurado no es un backup

## La regla 3-2-1

```text
3 copias de los datos
2 medios distintos (disco local + nube, por ejemplo)
1 copia fuera del sitio (offsite)
+ cifrado + verificación + prueba de restauración
```

## Qué respaldar (y qué no)

| Sí | No (o con cuidado) |
|---|---|
| Bases de datos (dump consistente) | `node_modules`, builds |
| `.env` y configs (cifrados) | Cachés temporales |
| Fotos / documentos | Basura de logs |
| Código (ya está en git) | Secretos en texto plano sin cifrar |

## Backup de bases de datos

Nunca copies el archivo de la BD caliente. Usa el dump:

```sh
# Mongo
docker exec mongo mongodump --archive=/tmp/dump.gz --gzip --db app
docker cp mongo:/tmp/dump.gz ./dump-$(date +%F).gz

# Postgres
pg_dump -Fc app > app-$(date +%F).dump

# SQLite
sqlite3 app.db ".backup 'app-$(date +%F).db'"
```

## restic: el estándar moderno

```sh
restic init --repo /mnt/backup/restic        # o s3:..., rclone:...
export RESTIC_PASSWORD='clave-fuerte'

restic -r /mnt/backup/restic backup ~/Documents ~/proyectos /etc
restic -r /mnt/backup/restic snapshots
restic -r /mnt/backup/restic check            # integridad
restic -r /mnt/backup/restic restore latest --target /tmp/restore
restic -r /mnt/backup/restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
```

Ventajas: deduplicado, cifrado, incremental real, restaura cualquier snapshot.

## rclone para offsite

```sh
rclone config                      # crea remoto (drive, s3, mega, b2...)
rclone sync /mnt/backup/restic remoto:backups/restic --progress
rclone check /mnt/backup/restic remoto:backups/restic
```

## Automatizar: cron o systemd timer

cron (`crontab -e`):

```text
30 3 * * * /home/tokyo/scripts/backup.sh >> /var/log/backup.log 2>&1
```

systemd timer (más robusto, logs en journal):

`/etc/systemd/system/backup.service`:

```ini
[Unit]
Description=Backup diario
[Service]
Type=oneshot
User=tokyo
ExecStart=/home/tokyo/scripts/backup.sh
```

`backup.timer`:

```ini
[Unit]
Description=Backup diario a las 03:30
[Timer]
OnCalendar=*-*-* 03:30:00
Persistent=true
[Install]
WantedBy=timers.target
```

```sh
sudo systemctl enable --now backup.timer
systemctl list-timers
```

## Script ejemplo

```bash
#!/usr/bin/env bash
set -euo pipefail
export RESTIC_REPOSITORY=/mnt/backup/restic
export RESTIC_PASSWORD_FILE=/home/tokyo/.restic-pass
docker exec mongo mongodump --archive=/tmp/dump.gz --gzip --db app
docker cp mongo:/tmp/dump.gz /tmp/dump.gz
restic backup /tmp/dump.gz ~/Documents ~/proyectos
restic forget --keep-daily 7 --keep-weekly 4 --prune
rclone sync "$RESTIC_REPOSITORY" remoto:backups/restic
rm -f /tmp/dump.gz
```

## Prueba de restauración (obligatoria)

```sh
# 1) restaura en un directorio temporal
restic restore latest --target /tmp/restore
# 2) comparación rápida
diff -r /tmp/restore/home/tokyo/Documents ~/Documents | head
# 3) restaura una BD y levántala
docker run --rm -v /tmp/restore:/b mongo mongorestore --archive=/b/dump.gz --gzip
```

Hazlo **una vez al mes** como mínimo. Un backup roto se descubre el peor día.

## Seguridad de los backups

- Cifrado siempre (restic lo hace); la clave del repo guardada fuera del mismo disco
- Permisos `600` en `.env` y claves
- Los backups de una máquina comprometida pueden estar envenenados: conserva snapshots antiguos (inmutables si se puede)
- En la nube: object lock / versionado para que un ransomware no borre los históricos

Ver también: [[16-SETUP-Y-SERVICIOS/01 - Servidor Linux desde Cero]]
