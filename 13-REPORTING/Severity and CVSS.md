---
tags: [pentest, reporting, cvss, severidad, riesgos]
---

# Severity and CVSS

Cómo asignar severidad de forma **coherente y defendible** sin limitarse al número automático.

## CVSS: qué significa cada métrica (v3.1)

| Grupo | Métrica | Valores rápidos | Para qué sirve |
|---|---|---|---|
| Base | **AV** (Attack Vector) | N(Network) / A(Adjacent) / L(Local) / P(Physical) | Desde dónde se puede atacar |
| Base | **AC** (Attack Complexity) | L / H | ¿Requiere condiciones especiales o race/ASLR? |
| Base | **PR** (Privileges Required) | N / L / H | ¿Necesita login previo? |
| Base | **UI** (User Interaction) | N / R | ¿Requiere que alguien haga clic o abra un archivo? |
| Base | **S** (Scope) | U(Unchanged) / C(Changed) | ¿El impacto sale del componente afectado a otro? |
| Base | **CIA** | Confidentiality / Integrity / Availability: H / L / N | Qué se pierde |
| Temporal | **E** (Exploit Code Maturity), **RL**, **RC** | X / H / F / P / U | Madurez del exploit y estado del parche |
| Ambiental | **CR / IR / AR**, **MAV/MAC/…** | según entorno | Ajuste a **tu** organización (criticidad real del activo) |

Ejemplo: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` = **9.8 Critical** (RCE sin auth, sin interacción).

## Bandas de severidad

| Banda | CVSS | Criterio práctico |
|---|---|---|
| **Crítica** | 9.0–10.0 | RCE sin autenticar en sistema expuesto, bypass total de auth, compromiso de raíz/dominio |
| **Alta** | 7.0–8.9 | RCE con auth baja, escalada local a root/SYSTEM, exfiltración masiva, credenciales admin |
| **Media** | 4.0–6.9 | Información sensible limitada, IDOR con datos no críticos, XSS reflejado, DoS local |
| **Baja** | 0.1–3.9 | Fuga de versión, headers faltantes, detalles de configuración de bajo impacto |
| **Informativa** | 0.0 | Observaciones / hardening sin explotación demostrada |

## Ajuste de contexto (lo que diferencia un buen informe)

Un **9.8 teórico** puede ser **Media** si:
- El servicio solo escucha en `127.0.0.1` dentro de una red aislada sin acceso desde usuarios.
- Requiere un atacante ya autenticado como admin (PR:H) o condiciones muy concretas (AC:H).
- El activo es un laboratorio sin datos reales ni conexión a producción.

Y un **7.5** puede ser **Crítica** si:
- Permite saltar de un usuario estándar a Domain Admin en un dominio con todo en producción.
- Hay exploit público activamente explotado (CISA KEV) e Internet expuesto.
- Encadena con otro hallazgo (p. ej. SSRF → IMDSv1 → credenciales cloud admin).

## Reglas de coherencia

```text
1. Usa SIEMPRE la misma versión de CVSS en todo el informe (3.1 o 4.0, no mezcles)
2. Adjunta el vector completo, no solo el número
3. Indica si la severidad es "base", "temporal" o "ajustada al entorno" y explica el porqué
4. Separa "riesgo técnico" de "impacto de negocio"
5. Prioriza remediación por: explotabilidad × exposición × impacto, no solo por CVSS
```

## Ejemplo de ajuste: SSHole (CVE-2026-123158)

| Escenario | Severidad ajustada | Motivo |
|---|---|---|
| Alpine expuesto a Internet + `alpine` con `doas` sin pass + hash `$6$` | **Crítica (9.8)** | RCE pre-auth → root |
| Alpine en red interna, sin cuentas `*` accesibles o `PasswordAuthentication no` | **No aplicable / Informativa** | No se cumplan precondiciones |
| `PasswordAuthentication yes` pero sin `doas`/sudo y usuario sin privilegios | **Alta (8.x)** | Acceso inicial sin auth, requiere segundo paso para root |

Ver [[13-REPORTING/Finding Template|Finding Template]], [[25-SERVICIOS-VULNERABLES/01 - Tabla Maestra|Tabla Maestra]] y [[00-INDEX/SCOPE-Y-AUTORIZACION|Scope y autorización]].
