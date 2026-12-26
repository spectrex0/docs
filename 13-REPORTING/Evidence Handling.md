---
tags: [pentest, reporting, evidencia, cadena-de-custodia, sha256]
---

# Evidence Handling

Cómo capturar, hashear, almacenar y entregar evidencia **sin alterarla ni filtrar secretos**.

## Principios

1. **Original intacto + copia de trabajo:** nunca analices ni edites el original.
2. **Hash de todo:** SHA-256 de capturas, logs, dumps y paquete final.
3. **Sin secretos reales:** aplica `REDACTED` a contraseñas, tokens, cookies, PII ([[14-RESOURCES/Secrets Hygiene]]).
4. **Trazabilidad:** quién, cuándo, desde qué IP, con qué comando y herramienta (versión).
5. **Cadena de custodia** si puede haber consecuencias legales o incidente real ([[20-MALWARE-DFIR/02 - DFIR Triage y Respuesta]]).

## Comandos (y para qué sirven)

| Comando | Para qué sirve |
|---|---|
| `sha256sum archivo \| tee SHA256SUMS` | Genera el hash del original y lo guarda junto a la evidencia |
| `sha256sum -c SHA256SUMS` | Verifica más tarde que nada se modificó |
| `mkdir -p evidencia/F-01 && chmod 700 evidencia` | Aísla la carpeta de evidencia con permisos estrictos |
| `script -q -c "comando" evidencia/F-01/sesion.txt` | Graba **entrada y salida** completas de una sesión (terminal typescript) |
| `tee evidencia/F-01/salida.txt` | Guarda la salida de un comando a la vez que la muestras |
| `tcpdump -i any -w evidencia/F-01/trafico.pcap` | Captura tráfico como evidencia binaria intacta |
| `date -u +'%Y-%m-%dT%H:%M:%SZ'` | Marca de tiempo UTC para el registro |
| `gpg -c evidencia/F-01.tar.gz` / `age -p -o evidencia.age` | Cifra el paquete antes de transferirlo |
| `tar -czf entrega.tar.gz evidencia/ && sha256sum entrega.tar.gz` | Empaqueta y hash final para el cliente |

## Nombrado consistente

```text
evidencia/
├── F-01-banner-nmap.txt          # salida de nmap -sV
├── F-01-poc.txt                  # comandos reproducibles + id/whoami
├── F-01-evidence.png             # captura (sin secretos visibles)
├── F-01-traffic.pcap             # captura si aporta valor
├── SHA256SUMS                    # hash de todos los archivos
└── README.txt                    # índice: fecha UTC, analista, herramientas, scope
```

## Registro de cadena de custodia

```markdown
| ID | Archivo | Fecha UTC | Analista | Herramienta / comando | SHA-256 | Notas |
|----|---------|-----------|----------|-----------------------|---------|-------|
| E-01 | F-01-poc.txt | 2026-12-25T15:03:00Z | REDACTED | ssh / paramiko | abc123… | REDACTED |
```

## Redacción / sanitización

```bash
# Antes de adjuntar una captura o log: comprobar que no hay secretos
grep -RiE 'password|token|Bearer|Set-Cookie|AKIA|gh[pousr]_' evidencia/ | head
# Sustituir en copias de trabajo (NUNCA en el original)
sed -i 's/REDACTED_REAL_VALUE/REDACTED/g' evidencia/copia_trabajo.txt
```

## En un incidente real (DFIR)

- **No** ejecutes `clear`, `history -c`, `shred` ni borres logs en el sistema comprometido.
- Adquiere RAM/disco con `dd`/`avml`/KAPE y calcula hash **antes** de analizar.
- Guarda el original en almacenamiento de solo lectura (WORM) o con hash notarizado.
- Registra cada acceso posterior a la evidencia.

Ver [[13-REPORTING/Pentest Report Template|Report Template]], [[13-REPORTING/Finding Template|Finding Template]] y [[06-POST-EXPLOITATION/Cleanup and Remediation|Cleanup and Remediation]].
