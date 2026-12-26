---
tags: [pentest, scope, autorizacion, legal, rules-of-engagement]
---

# Scope y Autorización

**Antes de ejecutar un solo comando ofensivo.** Todo el vault asume Autorización, Scope y CTF/lab propio. Sin documento firmado, no hay pentest: hay unauthorized access.

## Documentos que deben existir

| Documento | Qué define | Por qué importa |
|---|---|---|
| **Rules of Engagement (RoE)** | Ventanas de tiempo, contactos, canales, permitted techniques, restricciones (DoS, phishing, social engineering, escritura en producción), procedimiento de escalado | Límite legal y operativo del ejercicio |
| **Scope / Alcance** | IPs, rangos, dominios, aplicaciones, puertos y **exclusiones** explícitas (ej. «no tocar la pasarela de pagos») | Evita afectar sistemas de terceros o fuera de contrato |
| **Autorización firmada** | Quién autoriza, con qué cargo, fecha de inicio/fin, penalizaciones y firma | Respaldo legal |
| **Carta de no objeción / third-party** | Si un servicio externo (ISP, hosting, cloud) puede recibir tráfico del test | AWS/Azure/GCP requieren permiso para pentest en su infraestructura |
| **Plan de contingencia** | Qué hacer si un servicio cae o se activa un incidente real | Teléfono del cliente, persona de contacto 24/7, criterio de aborto |

## Checklist previa (marcar TODO)

- [ ] Contrato y RoE firmados y **vigentes hoy** (fecha de inicio/fin).
- [ ] Lista exacta de activos en scope y lista de **exclusiones**.
- [ ] Ventana horaria acordada (¿producción en horario laboral o fuera?).
- [ ] ¿Se permite DoS / fuzzing agresivo / credential spraying / phishing / post-exploitation / persistencia?
- [ ] ¿Qué credenciales se proporcionan y cuáles está prohibido crackear?
- [ ] Contacto de emergencia y criterio de **STOP** (caída de servicio, datos sensibles, sistema crítico).
- [ ] Comprobación de que las IPs del scope son **del cliente** (`whois`, `dig`, contrato) y no de un tercero.
- [ ] Aislamiento/backup acordado antes de exploits inestables (EternalBlue, BlueKeep, SMBGhost, kernel exploits).
- [ ] Registro de inicio (hora, analista, IP de origen, herramientas) y canal seguro de entrega de evidencia.

## Límites que NO se cruzan sin permiso expreso

| Acción | Por qué requiere autorización explícita |
|---|---|
| DoS / DDoS / flood / amplificación (NTP, Memcached, UDP) | Afecta disponibilidad y posiblemente a terceros |
| `hydra`/spraying contra cuentas reales | Puede producir **lockout** de usuarios legítimos |
| Phishing / malware / C2 | Implica a personas y puede violar leyes de privacidad |
| Escritura en producción, crear usuarios, instalar servicios | Riesgo de romper servicio o dejar persistencia |
| Borrar logs del cliente | Destruye evidencia y puede obstaculizar una investigación real |
| Exfiltrar datos reales | Viola confidencialidad; acordar siempre *muestra de prueba* o `REDACTED` |
| Escalar a sistemas fuera del scope (p. ej. cloud de otro proveedor) | Fuera de autorización → responsabilidad legal |

## Durante el ejercicio

```text
1. Verifica el activo contra la lista de scope ANTES de cada comando
2. Registra: hora, IP, herramienta, comando, resultado (evidencia con hash)
3. Si algo falla o hay impacto inesperado → STOP y avisa por el canal acordado
4. No reutilices credenciales ni accesos para «explorar» fuera de scope
5. Nunca publiques hallazgos, nombres o credenciales fuera del canal seguro
```

## CTF / laboratorio propio

En CTFs y labs propios las reglas las marca la plataforma:
- **HackTheBox / TryHackMe / VulnHub**: usa **solo** la VPN/red asignada; no escanees la red del provider ni otras máquinas de otros usuarios.
- **Laboratorio local**: aísla con `intnet` o `--network internal` (ver [[14-RESOURCES/Safe Lab Setup]]) para no alcanzar tu LAN real ni Internet.
- **Nunca** pruebes un PoC recién descargado contra una máquina que no sea desechable.

## Plantilla de registro de autorización (para tus notas)

```markdown
- Cliente / organización: REDACTED
- Alcance: IP/dominio → REDACTED
- Exclusiones: REDACTED
- Ventana: YYYY-MM-DD HH:MM a YYYY-MM-DD HH:MM (TZ)
- Techniques permitidas: recon, vuln scan, exploitation, post-ex (sin DoS)
- Contacto de emergencia: REDACTED
- Analista / IP de origen: REDACTED
- Acta de cierre: fecha + firma
```

Ver [[00-INDEX/INDEX|INDEX]], [[00-INDEX/Pentest Checklist|Pentest Checklist]], [[14-RESOURCES/Secrets Hygiene|Secrets Hygiene]] y [[06-POST-EXPLOITATION/Cleanup and Remediation|Cleanup and Remediation]].
