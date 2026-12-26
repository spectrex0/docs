---
tags: [pentest, privesc, windows, checklist, post-explotacion]
---

# Windows Privilege Escalation - Checklist

> Solo en **máquinas propias, GOAD/HTB/TryHackMe/VulnHub o alcance autorizado**. Objetivo: de usuario estándar a `NT AUTHORITY\SYSTEM` o administrador local.

## Orden de comprobación (más rápido → más complejo)

```text
1. whoami /groups y whoami /priv        → permisos/token actuales
2. systeminfo + hotfixes                → CVEs de kernel sin parchear
3. Servicios: path writable / unquoted  → [[Service Misconfigurations]], [[Unquoted Service Paths]]
4. AlwaysInstallElevated                → [[AlwaysInstallElevated]]
5. Tareas programadas / Run / IFEO      → claves de registro editables
6. DLL Hijacking / PATH                 → [[DLL Hijacking]]
7. Token privileges (SeImpersonate etc.)→ [[Token Privileges]]
8. Credenciales en archivos/registry    → [[Windows Enumeration Commands]]
9. AD / ACLs (si hay dominio)           → [[Active Directory Privilege Escalation]]
```

## Quick wins

| # | Vector | Cómo detectarlo | Resultado |
|---|---|---|---|
| 1 | `SeImpersonatePrivilege` / `SeDebugPrivilege` | `whoami /priv` | SYSTEM con JuicyPotato/PrintSpoofer/GodPotato (lab) |
| 2 | Servicio con `BINARY_PATH_NAME` sin comillas | `sc qc SERVICIO`; `wmic service get pathname` | SYSTEM al reiniciar el servicio |
| 3 | Servicio cuya carpeta/binario es writable | `icacls "C:\Program Files\App"` | Reemplazar EXE → SYSTEM |
| 4 | `AlwaysInstallElevated` = 1 (HKLM+HKCU) | `reg query ...\Policies\Microsoft\Windows\Installer` | MSI ejecutado como SYSTEM |
| 5 | Tarea programada que ejecuta binario editable | `Get-ScheduledTask \| ? State -ne Disabled` | SYSTEM en el próximo disparo |
| 6 | `SeLoadDriverPrivilege` | `whoami /priv` | Cargar driver vulnerable → SYSTEM |
| 7 | Hotfixes antiguos (Win 7/8/2008/2012) | `systeminfo`, `wmic qfe` | EternalBlue / MS08-067 / etc. |
| 8 | Credenciales en `Unattend.xml`, `sysprep`, IIS `web.config` | `dir /s /b C:\*unattend*` | Admin o hash NTLM |
| 9 | `Autorun`/`Run` keys writable | `reg query HKLM\...\Run` | Ejecución como usuario que inicia sesión |

## Reglas prácticas

- Comprueba **si ya eres admin** antes de escalar: `whoami /groups` → `S-1-5-32-544` (Administrators).
- Un usuario admin con UAC activo tiene **token filtrado** (`whoami /groups` muestra `Mandatory Label\Medium Mandatory Level` y `Enabled` en «BUILTIN\Administrators» = *Deny only*): hay que hacer *bypass de UAC* o usar `runas /netonly`/`ShellExecute` elevado en lab.
- Antes de reiniciar un servicio: **snapshot**, porque un servicio crítico puede tumbar la máquina.
- Documenta: usuario inicial, vector, comando, `whoami /all` final y mitigación.

Ver [[08-PRIVESC-WINDOWS/Windows Enumeration Commands|Enumeration Commands]], [[08-PRIVESC-WINDOWS/Service Misconfigurations|Service Misconfigurations]], [[08-PRIVESC-WINDOWS/Token Privileges|Token Privileges]].
