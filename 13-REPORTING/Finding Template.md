---
tags: [pentest, reporting, finding, plantilla]
---

# Finding Template

Copia esta plantilla para **cada hallazgo**. Debe permitir que el equipo del cliente reproduzca, entienda y corrija el problema sin ambigüedad.

```markdown
## F-0X — [Título claro e impactante]

| Campo | Valor |
|---|---|
| **Severidad** | Crítica / Alta / Media / Baja / Informativa |
| **CVSS v3.1 / v4.0** | X.X (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`) |
| **CWE / CVE** | CWE-XXX / CVE-YYYY-NNNNN |
| **Activo** | `IP:puerto` o `https://host/ruta` |
| **Servicio / versión** | `OpenSSH 10.3_p1-r1 sobre Alpine 3.24 (musl)` |
| **Autenticación requerida** | No / Sí (usuario estándar / admin) |
| **Estado** | Verificado (explotado en autorizado) / Teórico (solo versión) |
| **Fecha** | YYYY-MM-DD |

### Descripción
Explicación en lenguaje claro de la debilidad y por qué existe.

### Precondiciones
- ...
- ...

### Prueba de concepto (reproducible, sin secretos reales)
```sh
# Comandos exactos o pasos numerados; sustituir secretos por REDACTED
```

### Evidencia
- Captura `F-0X-evidence.png` (sha256: `...`)
- Salida de comando `F-0X-output.txt` (sha256: `...`)

### Impacto
Qué puede hacer un atacante: RCE, robo de credenciales, escalada, movimiento lateral,
impacto en confidencialidad / integridad / disponibilidad y **consecuencia de negocio**.

### Mitigación
1. **Inmediata:** ...
2. **Definitiva:** ...
3. **Verificación tras el parche:** `comando` → salida esperada

### Referencias
- Advisory oficial / CVE / CWE / [[25-SERVICIOS-VULNERABLES/06 - SSHole CVE-2026-123158 Alpine|nota interna]]
```

## Ejemplo rellenado (abreviado)

```markdown
## F-01 — Bypass de autenticación SSH en Alpine (sshole)

| Campo | Valor |
|---|---|
| Severidad | Crítica (ajustada: expuesto a Internet + doas sin pass) |
| CVSS | 9.8 |
| CVE | CVE-2026-123158 |
| Activo | 203.0.113.10:22 |
| Servicio | OpenSSH 10.3_p1-r1, Alpine 3.24, sin PAM, PasswordAuthentication yes |

### Descripción
musl crypt() devuelve "*" ante contraseñas >256 bytes; coincide con cuentas
cuyo campo en /etc/shadow es "*" y permite login sin contraseña válida.

### Prueba de concepto
1. `ssh alpine@203.0.113.10` → primer intento: contraseña cualquiera (falla)
2. Segundo intento en la misma conexión: 300 × "A" → shell como `alpine`
3. `doas sh` → root

### Impacto
RCE pre-autenticación → root → compromiso total del host y credenciales cloud.

### Mitigación
`apk upgrade -U -a && rc-service sshd restart` (versión corregida 10.3_p1-r2)
o `PasswordAuthentication no`. Verificar: `sshd -T | grep passwordauthentication`.
```

Ver [[13-REPORTING/Pentest Report Template|Report Template]], [[13-REPORTING/Severity and CVSS|Severity and CVSS]] y [[13-REPORTING/Evidence Handling|Evidence Handling]].
