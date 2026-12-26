---
tags: [pentest, privesc, windows, enumeracion, comandos]
---

# Windows Enumeration Commands

> Cada bloque indica **para qué sirve** el comando. Solo en lab propio o scope autorizado.

## Sistema y parches

| Comando | Para qué sirve |
|---|---|
| `whoami /all` | Usuario, SID, grupos y **privilegios habilitados** (lo primero que miras) |
| `systeminfo` | OS, build, arquitectura, dominio, RAM y lista de hotfixes |
| `wmic qfe list brief` | Hotfixes instalados en formato compacto (para cruzar con CVEs) |
| `wmic os get Caption,Version,OSArchitecture` | Versión exacta del sistema operativo |
| `hostname`, `ipconfig /all`, `route print`, `arp -a` | Identidad, red, rutas y vecinos ARP |
| `netstat -ano` / `Get-NetTCPConnection -State Listen` | Puertos abiertos y PID del proceso dueño |
| `tasklist /v` / `Get-Process` | Procesos con usuario y ventana |
| `Get-CimInstance Win32_Process \| Select ProcessId,Name,CommandLine` | Línea de comando completa de cada proceso (secretos, rutas) |

## Usuarios, grupos y políticas

| Comando | Para qué sirve |
|---|---|
| `net user` / `Get-LocalUser` | Cuentas locales |
| `net user USER` | Detalles de una cuenta: grupos, última conexión, caducidad |
| `net localgroup administrators` / `Get-LocalGroupMember -Group Administrators` | Quién es admin local |
| `net group "Domain Admins" /domain` | Admins del dominio |
| `net accounts` / `Get-ADDefaultDomainPasswordPolicy` | Política de contraseñas y **lockout threshold** (antes de cualquier spraying) |
| `gpresult /h C:\Windows\Temp\gp.html` | Políticas de grupo aplicadas (donde aparece AlwaysInstallElevated) |

## Servicios, tareas y persistencia

| Comando | Para qué sirve |
|---|---|
| `sc query state= all` | Lista todos los servicios y su estado |
| `sc qc SERVICIO` | Muestra `BINARY_PATH_NAME`, `START_TYPE`, `SERVICE_START_NAME` ( usuario ) |
| `wmic service get name,displayname,pathname,startmode \| findstr /i "auto"` | Servicios con arranque automático y su ruta (buscar sin comillas o path editable) |
| `Get-ScheduledTask \| Where State -ne Disabled` | Tareas programadas activas |
| `schtasks /query /fo LIST /v` | Detalle de tareas: comando, usuario que la ejecuta y disparador |
| `reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` | Programas al inicio (HKLM = todos los usuarios) |
| `reg query HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` | Programas al inicio del usuario actual |
| `reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options" /s` | Depuradores asociados a binarios (persistencia / IFEO) |
| `Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services' \| Select PSChildName,ImagePath` | Rutas de imagen de servicios desde el registro |

## Permisos y archivos con credenciales

```powershell
# icacls: para qué sirve → muestra quién puede leer/escribir/modificar cada ruta
icacls "C:\Program Files\MiApp"
icacls "C:\Windows\System32\Tasks" /grant USER:F     # SOLO EN LAB: dar control total

# Buscar archivos de configuración y credenciales (para qué sirve: localizar secretos)
Get-ChildItem -Path C:\ -Recurse -ErrorAction SilentlyContinue `
  -Include *.config,*.ini,*.env,*.xml,unattend.xml,sysprep.inf,*.kdbx,*.pfx |
  Select-Object -ExpandProperty FullName
```

| Archivo / ubicación | Por qué interesa |
|---|---|
| `C:\Windows\Panther\Unattend.xml`, `C:\Windows\sysprep\sysprep.xml` | Contraseñas de administrador en claro o Base64 en instalaciones desatendidas |
| `C:\inetpub\wwwroot\web.config` | Cadenas de conexión a SQL |
| `C:\Users\*\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt` | Historial de PowerShell con comandos y secretos |
| `C:\Windows\System32\config\SAM`, `SYSTEM`, `SECURITY` | Hives para `impacket-secretsdump` offline |
| `C:\ProgramData\` / `C:\Users\Public\` | Configs, respaldos y scripts con permisos laxo |

## Event logs y herramientas automáticas

```powershell
# Event IDs: para qué sirven → 4624 login OK, 4625 fallido, 4672 privilegios, 4688 proceso, 7045 servicio nuevo, 1102 log borrado
Get-WinEvent -LogName Security -MaxEvents 30 | Select TimeCreated,Id,Message
```

```sh
# WinPEAS: recopila automáticamente todo lo anterior y marca lo explotable
winpeas.exe            # o winpeas.bat / winpeas.ps1
# Seatbelt: auditoría de configuración local (Ghostpack)
Seatbelt.exe all
# PowerView / SharpHound: enumeración AD (ver 17-ACTIVE-DIRECTORY)
```

Ver [[08-PRIVESC-WINDOWS/Windows Privilege Escalation Checklist|Checklist]].
