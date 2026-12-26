---
tags: [pentest, privesc, windows, tokens, impersonation]
---

# Token Privileges (Potato / SeImpersonate)

Cuando tu usuario tiene **privilegios de token** peligrosos, puedes impersonar el token de un proceso privilegiado (SYSTEM) sin modificar archivos ni servicios. Solo en **lab / scope autorizado**.

## Comprobar privilegios

| Comando | Para qué sirve |
|---|---|
| `whoami /priv` | Lista privilegios y si están **Enabled** o **Disabled** |
| `whoami /groups` | Grupos y SID, incluido el *Mandatory Integrity Level* (Medium/High) |
| `Get-TokenPrivileges` (PowerShell / PowershellEmpire) | Equivalente por cmdlet |
| `process hacker` / `Process Explorer` → *Security* | Ver token de cualquier proceso y sus privilegios |

## Privilegios que importan

| Privilegio | Quién lo tiene normalmente | Qué permite |
|---|---|---|
| `SeImpersonatePrivilege` | **IIS / ASP.NET / SQL Server / servicios de red** | Suplantar tokens de otros usuarios vía DCOM/RPC → SYSTEM (*Potato*) |
| `SeAssignPrimaryTokenPrivilege` | Servicios de backup / IIS | Asignar token primario a un nuevo proceso |
| `SeDebugPrivilege` | Administradores locales | Abrir cualquier proceso (`OpenProcess`) → inyectar o dumpear LSASS (p. ej. `procdump -ma lsass.exe`) |
| `SeLoadDriverPrivilege` | Administradores / algunos servicios | Cargar driver en kernel → abuso de drivers vulnerables |
| `SeTakeOwnershipPrivilege` | Administradores | Tomar propiedad de archivos protegidos |
| `SeRestorePrivilege` / `SeBackupPrivilege` | Backup Operators | Escribir/leer archivos sin importar ACL |
| `SeCreateTokenPrivilege` | LocalSystem | Crear tokens arbitrarios |

> `Disabled` no significa inutilizable: muchos privilegios se pueden **habilitar** en tu propio token con `Se` tools o `EnableTokenPrivilege` si el proceso los posee.

## Técnicas "Potato" (lab)

| Herramienta | Escenario | Concepto |
|---|---|---|
| **PrintSpoofer** | Windows 10/Server 2016+ con `SeImpersonatePrivilege` | Fuerza a `Spooler` a autenticarse contra un pipe malicioso → impersona SYSTEM |
| **GodPotato / SweetPotato** | Versiones modernas | Abuso de DCOM/RPC para obtener token SYSTEM |
| **JuicyPotato** | Windows 7/8/Server 2008/2012 | Abuso de `BITS`/DCOM + CLSID (requiere CLSID válido del OS) |
| **RoguePotato** | Windows 10/Server 2019 | Redirige OXID resolver a un servidor rogue en `127.0.0.1:135` |
| **Lsass /token impersonation** | `SeDebugPrivilege` | Abrir LSASS y usar su token o dumpear hashes |

Ejemplo en laboratorio (PrintSpoofer):

```bat
:: Para qué sirve: lanza cmd.exe como NT AUTHORITY\SYSTEM usando SeImpersonatePrivilege
PrintSpoofer.exe -i -c cmd
:: Alternativa: ejecutar un comando concreto
PrintSpoofer.exe -c "whoami > C:\Windows\Temp\proof.txt"
```

Con Metasploit:

```msf
use exploit/windows/local/print_spoofer      # según versión de módulos
set SESSION <id>
run
```

## Si tienes `SeDebugPrivilege` y eres admin local con UAC

- `procdump.exe -ma lsass.exe lsass.dmp` → `pypykatz lsa minidump lsass.dmp` (ver [[06-POST-EXPLOITATION/Credential Dumping y Pivoting]]).
- Inyectar en un proceso que ya corre como High/SYSTEM (solo con permiso).

## Defensa

```text
- Quitar SeImpersonatePrivilege a cuentas de servicio siempre que sea posible
- Ejecutar servicios con cuentas virtuales / gMSA de menor privilegio
- Deshabilitar el servicio Print Spooler si no se usa (PrintNightmare + PrintSpoofer)
- Habilitar UAC restrictivo y Protected Users / Credential Guard / LSA Protection (RunAsPPL)
- Monitorizar creación de procesos SYSTEM desde cuentas de servicio y eventos 4672/4688
```

Ver [[08-PRIVESC-WINDOWS/Windows Privilege Escalation Checklist|Checklist]] y [[06-POST-EXPLOITATION/Credential Dumping y Pivoting|Credential Dumping]].
