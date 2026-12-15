---
tags: [pentest, red-team, phishing, social-engineering]
created: 2026-12-14
---
# Phishing Autorizado (Red Team)

> [!abstract] Campañas de concientización y red team con permiso por escrito
> Sin contrato/scope, esto no es pentesting: es delito.

## Antes de empezar (checklist legal)

- [ ] Autorización escrita: dominios de campaña, destinatarios, fechas, horario
- [ ] Scope: qué dominios se pueden imitar, qué datos se pueden recolectar
- [ ] Datos canary: nunca credenciales reales; landing que descarta o avisa
- [ ] Contacto de emergencia en el cliente
- [ ] Plan si alguien real cae (avisar y cerrar)
- [ ] No suplantar marcas/terceros fuera de scope

## Objetivo de un ejercicio sano

```text
medir: tasa de clic, tasa de entrega de credenciales (si permitido),
       tasa de reporte a seguridad, tiempo hasta el reporte
NO: humillar a empleados ni usar lo capturado fuera del ejercicio
```

## Infraestructura

```text
dominio parecido (que TÚ registres): corp-login-verify.com
SPF/DKIM/DMARC configurados para el dominio de campaña
servidor de tracking + landing page
opcional: proxy inverso para capturar MFA (solo red team con permiso)
```

Herramientas:
- **GoPhish** (open source): campañas, plantillas, landing, métricas.
```sh
docker run -p 3333:3333 -p 80:80 gophish/gophish
# UI en https://localhost:3333 (admin)
```
- **Evilginx2**: proxy phishing para MFA. Solo en engagements formales donde el objetivo es demostrar riesgo de MFA. Es la razón por la que existen passkeys/FIDO2.
- **Zphisher / SET** (en lab, obsoletas para real).

## Flujo con GoPhish

1. **Sending Profile**: SMTP (tu propio servidor o el laboratorio).
2. **Email Template**: asunto, cuerpo, tracking pixel `{{.Tracker}}`, link `{{.URL}}`.
3. **Landing Page**: formulario que NO guarde credenciales reales (o con consentimiento), o página educativa.
4. **Group**: lista de emails del scope.
5. **Campaign**: template + landing + group + URL.

Métricas que salen: enviados, abiertos, clics, enviados de datos, reportados.

## Ejemplo de email (lab, sin marca real)

```text
Asunto: Acción requerida: revisa tu acceso

Hola {{nombre}},
Detectamos un inicio de sesión desde un dispositivo nuevo.
Verifica tus accesos aquí: {{url}}

Si no fuiste tú, ignora este mensaje.
```

## Después de la campaña

- Reporte con métricas agregadas, no nombres (salvo que el cliente lo pida).
- Recomendaciones: MFA resistente a phishing (passkeys/FIDO2), DMARC `p=reject` en el dominio real, filtrado de correo, entrenamiento, cultura de reporte fácil.
- Reunión de lecciones aprendidas.

## Defensas que de verdad paran phishing

| Defensa | Por qué |
|---|---|
| Passkeys / FIDO2 | No se pueden replay, aunque el proxy capture la sesión |
| MFA number matching | Dificulta el simple push fatigue |
| DMARC p=reject + SPF/DKIM | Los dominios imitados se filtran mejor |
| Filtro de correo + sandbox de adjuntos | Reduce el volumen |
| Botón "reportar phishing" | Convierte empleados en sensores |
| Password manager (dominio) | No autocompleta en dominios falsos |

> Si un cliente te pide "hacer phishing a sus empleados y capturar contraseñas", el resultado debe ser métricas y conciencia, no contraseñas guardadas. Documenta cómo se trataron los datos.
