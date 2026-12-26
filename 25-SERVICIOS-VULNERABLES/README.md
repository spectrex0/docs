---
tags: [pentest, servicios, vulnerabilidades, cve, exploitation, laboratorio]
---

# 25 - SERVICIOS VULNERABLES

Catálogo de **servicios vulnerables, puertos, versiones afectadas, CVE y forma de explotación** para laboratorios propios, CTFs (HTB / TryHackMe / VulnHub / Metasploitable) y auditorías **con permiso por escrito**.

> ⚠️ **Regla del vault:** todo lo de aquí se ejecuta únicamente contra activos propios o dentro del scope autorizado. Nunca contra terceros. Ver [[00-INDEX/INDEX|INDEX]] y [[24-COMANDS/README|24 - COMANDS]].

## Índice

| Archivo | Contenido |
|---|---|
| [[25-SERVICIOS-VULNERABLES/01 - Tabla Maestra\|01 - Tabla Maestra]] | Tabla enorme puerto → servicio → versión → CVE → vector |
| [[25-SERVICIOS-VULNERABLES/02 - FTP SSH Telnet SMTP DNS\|02 - FTP SSH Telnet SMTP DNS]] | vsftpd, ProFTPD, OpenSSH, libssh, Exim, Sendmail, dnsmasq, IRC, Telnet |
| [[25-SERVICIOS-VULNERABLES/03 - SMB RDP VNC SNMP NFS\|03 - SMB RDP VNC SNMP NFS]] | EternalBlue, SMBGhost, Samba, BlueKeep, VNC, SNMP, NFS, IPMI |
| [[25-SERVICIOS-VULNERABLES/04 - Bases de Datos y Cache\|04 - Bases de Datos y Cache]] | Redis, Memcached, MongoDB, Elasticsearch, PostgreSQL, MySQL, MSSQL, CouchDB, Docker API |
| [[25-SERVICIOS-VULNERABLES/05 - Web Servidores y Aplicaciones\|05 - Web Servidores y Aplicaciones]] | Tomcat, Jenkins, WebLogic, Struts, Apache, Log4Shell, Exchange, Citrix, Confluence, WordPress |
| [[25-SERVICIOS-VULNERABLES/06 - SSHole CVE-2026-123158 Alpine\|06 - SSHole CVE-2026-123158 Alpine]] | **El bug de SSH en Alpine con contraseña de 300 caracteres**, análisis completo, lab y remediación |
| [[25-SERVICIOS-VULNERABLES/07 - Laboratorios y Verificacion\|07 - Laboratorios y Verificación]] | Montar labs seguros, checklist pre-exploit, limpieza y mitigaciones |

## Cómo usar este catálogo

```sh
# 1) Descubre puertos y versiones
nmap -sC -sV -oA recon TARGET

# 2) Comprueba vulnerabilidades conocidas con NSE
nmap -p 1-65535 --script vuln TARGET

# 3) Contrasta versión contra la tabla maestra
# 4) Abre el playbook correspondiente y confirma PRECONDICIONES antes de lanzar nada
# 5) Documenta evidencia, impacto y mitigación (ver 13-REPORTING)
```

### Plantilla de entrada (para añadir nuevas)

```markdown
### Servicio X — CVE-YYYY-NNNNN
- **Puerto:** <puerto/tipo>
- **Versión vulnerable:** <rango exacto>
- **Precondiciones:** <sin auth / auth válida / config concreta>
- **Detección:** `nmap ...` / banner / endpoint
- **Explotación (lab):** comando estándar y qué hace
- **Éxito:** cómo verificar que funcionó
- **Mitigación:** versión corregida + config segura
```

## Atajos de detección rápida por puerto

| Puerto | Servicio | Primer comando |
|---|---|---|
| 21 | FTP | `nmap -p21 -sV --script ftp-anon,ftp-syst TARGET` |
| 22 | SSH | `nmap -p22 -sV --script ssh-hostkey,ssh-auth-methods TARGET` |
| 23 | Telnet | `telnet TARGET`; `hydra -l root -P rockyou.txt telnet://TARGET` |
| 25/587 | SMTP | `nmap -p25 --script smtp-commands,smtp-enum-users TARGET` |
| 53 | DNS | `dig @TARGET AXFR DOMAIN`; `nmap -p53 --script dns-zone-transfer TARGET` |
| 80/443 | HTTP(S) | `whatweb TARGET`; `nuclei -u http://TARGET -t cves/` |
| 111/2049 | RPC/NFS | `showmount -e TARGET`; `rpcinfo -p TARGET` |
| 139/445 | SMB | `nmap -p445 --script smb-vuln-* TARGET`; `enum4linux-ng TARGET` |
| 161 | SNMP | `snmpwalk -v2c -c public TARGET` |
| 389/636 | LDAP | `ldapsearch -x -H ldap://TARGET -b 'DC=...' '(objectClass=*)'` |
| 3389 | RDP | `nmap -p3389 --script rdp-ntlm-info,rdp-vuln-ms12-020 TARGET` |
| 5900 | VNC | `nmap -p5900 --script vnc-info TARGET` |
| 6379 | Redis | `redis-cli -h TARGET INFO` |
| 8080 | Tomcat/Jenkins | `curl -i http://TARGET:8080/manager/html` |
| 9200 | Elasticsearch | `curl -i http://TARGET:9200/` |
| 11211 | Memcached | `echo stats | nc TARGET 11211` |
| 27017 | MongoDB | `mongosh --host TARGET --eval 'db.runCommand({buildInfo:1})'` |
| 2375 | Docker API | `curl -i http://TARGET:2375/version` |

## Caso destacado de 2026

**CVE-2026-123158 ("sshole")** — OpenSSH < 10.6p2 sobre **Alpine Linux / musl sin PAM** + `PasswordAuthentication yes`: una contraseña de **257 a 1024 bytes** (típicamente 300 `A`s) permite entrar en cuentas con `*` en `/etc/shadow`, y en imágenes cloud de Alpine subir a root vía `doas` sin contraseña. Desarrollo completo en [[25-SERVICIOS-VULNERABLES/06 - SSHole CVE-2026-123158 Alpine|06 - SSHole CVE-2026-123158 Alpine]].
