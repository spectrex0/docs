---
tags: [pentest, index, moc]
---

# INDEX - Pentesting Vault

Punto de entrada principal. Todo el contenido asume **pentesting autorizado, CTF, laboratorio propio o auditoría con permiso por escrito**.

## 00 - Reglas y preparación

- [[00-INDEX/SCOPE-Y-AUTORIZACION|Scope y autorización]]
- [[00-INDEX/Pentest Checklist|Checklist general de pentest]]
- [[14-RESOURCES/Safe Lab Setup|Safe Lab Setup]]
- [[14-RESOURCES/Secrets Hygiene|Secrets Hygiene]]

## 01 - Recon

- [[01-RECON/Recon Flow|Recon Flow]]
- [[01-RECON/NMAP|Nmap base]]
- [[01-RECON/Nmap Advanced|Nmap Advanced]]
- [[01-RECON/Subdomain Enumeration|Subdomain Enumeration]]
- [[01-RECON/DNS Enumeration|DNS Enumeration]]
- [[01-RECON/HTTP Recon|HTTP Recon]]
- [[01-RECON/OSINT & Leak Checks|OSINT & Leak Checks]]
- [[02-ENUMERATION/VULN SERVERS|VULN SERVERS - ejemplos propios]]

## 02 - Enumeration

- [[02-ENUMERATION/WORDLIST ATTACK|WORDLIST ATTACK - wordlists, ffuf, hydra]]
- [[02-ENUMERATION/SMB Samba Enumeration|SMB / Samba]]
- [[02-ENUMERATION/FTP Enumeration|FTP]]
- [[02-ENUMERATION/SSH Enumeration|SSH]]
- [[02-ENUMERATION/RDP Enumeration|RDP]]
- [[02-ENUMERATION/SNMP Enumeration|SNMP]]
- [[02-ENUMERATION/LDAP Active Directory Enumeration|LDAP / Active Directory]]
- [[02-ENUMERATION/Kerberos Enumeration|Kerberos]]
- [[02-ENUMERATION/Database Enumeration|Databases]]
- [[25-SERVICIOS-VULNERABLES/01 - Tabla Maestra|Servicios vulnerables y versiones]]

## 03 - Web

- [[03-WEB/PHP EXPLOITS|PHP EXploits / webshells en laboratorio]]
- [[03-WEB/Web Content Discovery|Content Discovery]]
- [[03-WEB/Virtual Host Enumeration|Virtual Hosts]]
- [[03-WEB/SQL Injection|SQL Injection]]
- XSS *(pendiente)*
- CSRF *(pendiente)*
- LFI / RFI / Path Traversal *(pendiente)*
- Command Injection *(pendiente)*
- File Upload *(pendiente)*
- SSTI *(pendiente)*
- [[03-WEB/SSRF|SSRF]]
- XXE *(pendiente)*
- IDOR *(pendiente)*
- [[03-WEB/JWT|JWT]]
- [[03-WEB/API Testing|API Testing]]
- [[03-WEB/WordPress|WordPress]]
- [[03-WEB/UASD APP API|UASD APP API - notas propias]]

## 04 - Exploits

- [[25-SERVICIOS-VULNERABLES/README|Service Exploitation Playbooks]]
- [[25-SERVICIOS-VULNERABLES/01 - Tabla Maestra|Service Version Playbooks]]
- [[24-COMANDS/05 - Recon y Enumeracion|Exploit Research / Recon]]
- [[24-COMANDS/01 - Kali Linux Esencial|Metasploit y herramientas Kali]]
- [[05-REVERSE-SHELLS/Listeners y Payloads|Msfvenom y payloads]]
- [[25-SERVICIOS-VULNERABLES/07 - Laboratorios y Verificacion|Exploit Safety Checklist]]

## 05 - Reverse Shells

- [[05-REVERSE-SHELLS/Reverse Shells|Reverse Shells]]
- [[05-REVERSE-SHELLS/Shell Upgrades|Shell Upgrades - TTY]]
- [[05-REVERSE-SHELLS/Listeners y Payloads|Listeners y Payloads]]

## 06 - Post Exploitation

- [[06-POST-EXPLOITATION/Post Exploitation Checklist|Post Exploitation Checklist]]
- [[06-POST-EXPLOITATION/Persistence Testing - Authorized|Persistence Testing - Authorized]]
- [[06-POST-EXPLOITATION/Linux Post Exploitation|Linux Post Exploitation]]
- [[06-POST-EXPLOITATION/Windows Post Exploitation|Windows Post Exploitation]]
- [[06-POST-EXPLOITATION/Cleanup and Remediation|Cleanup and Remediation]]
- [[06-POST-EXPLOITATION/Credential Dumping y Pivoting|Credential Dumping y Pivoting]]

## 07 - PrivEsc Linux

- [[07-PRIVESC-LINUX/Linux Privilege Escalation Checklist|Checklist]]
- [[07-PRIVESC-LINUX/Linux Enumeration Commands|Enumeration Commands]]
- [[07-PRIVESC-LINUX/SUID SGID Capabilities|SUID / SGID / Capabilities]]
- [[07-PRIVESC-LINUX/Sudo Misconfigurations|Sudo Misconfigurations]]
- [[07-PRIVESC-LINUX/Cron PATH Wildcards|Cron / PATH / Wildcards]]
- [[07-PRIVESC-LINUX/Kernel Exploits|Kernel Exploits]]

## 08 - PrivEsc Windows

- [[08-PRIVESC-WINDOWS/Windows Privilege Escalation Checklist|Checklist]]
- [[08-PRIVESC-WINDOWS/Windows Enumeration Commands|Enumeration Commands]]
- [[08-PRIVESC-WINDOWS/Service Misconfigurations|Service Misconfigurations]]
- [[08-PRIVESC-WINDOWS/Unquoted Service Paths|Unquoted Service Paths]]
- [[08-PRIVESC-WINDOWS/DLL Hijacking|DLL Hijacking]]
- [[08-PRIVESC-WINDOWS/Token Privileges|Token Privileges]]
- [[08-PRIVESC-WINDOWS/AlwaysInstallElevated|AlwaysInstallElevated]]
- [[08-PRIVESC-WINDOWS/Active Directory Privilege Escalation|Active Directory PrivEsc]]

## 09 - Passwords

- [[09-PASSWORDS/Password Attacks|Password Attacks]]
- [[09-PASSWORDS/Hydra|Hydra]]
- [[09-PASSWORDS/John The Ripper|John The Ripper]]
- [[09-PASSWORDS/Hashcat|Hashcat]]
- [[09-PASSWORDS/Hash Identification|Hash Identification]]
- [[09-PASSWORDS/Wordlists and Mutations|Wordlists and Mutations]]
- [[09-PASSWORDS/Credential Spraying Checklist|Credential Spraying Checklist]]

## 10 - Networking / OPSEC

- [[10-NETWORKING-OPSEC/enmascarar IP|Enmascarar IP - proxychains + Tor]]
- [[10-NETWORKING-OPSEC/SSH Tunnels|SSH Tunnels]]
- [[10-NETWORKING-OPSEC/Pivoting|Pivoting]]
- [[10-NETWORKING-OPSEC/Traffic Capture|Traffic Capture]]
- [[10-NETWORKING-OPSEC/Servidor local para compartir archivos mediante tunel|Compartir archivos con tunnel]]
- [[10-NETWORKING-OPSEC/AP|Wi-Fi AP mode]]
- [[10-NETWORKING-OPSEC/OPSEC Checklist|OPSEC Checklist]]

## 11 - Mobile

- [[23-ANDROID-REV/APK-REVERSE-ENG|APK REV (React Native)]]
- [[11-MOBILE/Android Reverse Engineering|Android Reverse Engineering]]
- [[11-MOBILE/ADB Commands|ADB Commands]]
- [[11-MOBILE/Frida Objection|Frida + Objection]]
- [[11-MOBILE/Mobile API Testing|Mobile API Testing]]
- [[11-MOBILE/Secrets Scanning|Secrets Scanning]]
- [[11-MOBILE/UASD APP|UASD APP - notas propias]]
- [[11-MOBILE/STUDIANTE APP|STUDIANTE APP - informe propio]]

## 12 - CTF

- [[12-CTF/CTF Methodology|CTF Methodology]]
- [[12-CTF/Metodologia por Tipo de Reto|Metodología por Tipo de Reto]]
- [[12-CTF/Web CTF Quick Wins|Web CTF Quick Wins]]
- [[12-CTF/Reverse Engineering CTF|Reverse Engineering CTF]]
- [[12-CTF/Binary Exploitation|Binary Exploitation]]
- [[12-CTF/Crypto CTF|Crypto CTF]]
- [[12-CTF/Steganography|Steganography]]
- [[12-CTF/Forensics CTF|Forensics CTF]]
- [[12-CTF/HTB|HTB]]
- [[12-CTF/CTF Lazysysadmin|CTF Lazysysadmin]]
- [[12-CTF/ROOT ME - RIPv1 - no authentication|ROOT ME - RIPv1]]

## 13 - Reporting

- [[13-REPORTING/Pentest Report Template|Pentest Report Template]]
- [[13-REPORTING/Finding Template|Finding Template]]
- [[13-REPORTING/Severity and CVSS|Severity and CVSS]]
- [[13-REPORTING/Evidence Handling|Evidence Handling]]

## 14 - Recursos

- [[25-SERVICIOS-VULNERABLES/README|Vulnerable Services Catalog]]
- [[24-COMANDS/05 - Recon y Enumeracion|Wordlists]]
- [[24-COMANDS/README|Toolbox / Comandos]]
- [[14-RESOURCES/References|References]]

## 15 - Backend & Frontend (dev stack → carpeta `22-DEVELOPMENT`)

- [[22-DEVELOPMENT/00 - MOC Backend Frontend|00 - MOC Backend Frontend]]
- [[22-DEVELOPMENT/01 - Bun Runtime|01 - Bun Runtime]]
- [[22-DEVELOPMENT/02 - TypeScript Esencial|02 - TypeScript Esencial]]
- [[22-DEVELOPMENT/03 - Elysia.js Backend|03 - Elysia.js Backend]]
- [[22-DEVELOPMENT/04 - MongoDB y Prisma|04 - MongoDB y Prisma]]
- [[22-DEVELOPMENT/05 - Frontend React Vite TS|05 - Frontend React Vite TS]]
- [[22-DEVELOPMENT/06 - Full-Stack Elysia Eden Prisma|06 - Full-Stack Elysia Eden Prisma]]
- [[22-DEVELOPMENT/07 - Trucos y Comandos|07 - Trucos y Comandos]]
- [[22-DEVELOPMENT/08 - Errores Comunes y Debug|08 - Errores Comunes y Debug]]
- [[22-DEVELOPMENT/09 - Testing|09 - Testing]]
- [[22-DEVELOPMENT/10 - Despliegue y DevOps|10 - Despliegue y DevOps]]
- [[22-DEVELOPMENT/11 - Seguridad y Produccion|11 - Seguridad y Produccion]]
- [[22-DEVELOPMENT/12 - Expo Mobile y Reusar el Stack|12 - Expo Mobile y Reusar el Stack]]
- [[22-DEVELOPMENT/13 - Servicios Gratis sin Tarjeta|13 - Servicios Gratis sin Tarjeta]]
- [[22-DEVELOPMENT/14 - Mongo Avanzado Jobs y Observabilidad|14 - Mongo Avanzado Jobs y Observabilidad]]
- [[22-DEVELOPMENT/15 - Arquitectura y Patrones Avanzados|15 - Arquitectura y Patrones Avanzados]]
- [[22-DEVELOPMENT/16 - Auth Avanzada y Autorizacion|16 - Auth Avanzada y Autorizacion]]
- [[22-DEVELOPMENT/17 - Rendimiento y Escalado|17 - Rendimiento y Escalado]]
- [[22-DEVELOPMENT/18 - CICD y Entornos|18 - CICD y Entornos]]
- [[22-DEVELOPMENT/19 - Observabilidad y Operaciones|19 - Observabilidad y Operaciones]]
- [[22-DEVELOPMENT/20 - Producto Real Uploads Email y Versionado|20 - Producto Real Uploads Email y Versionado]]
- [[22-DEVELOPMENT/21 - Sistemas Distribuidos y Resiliencia|21 - Sistemas Distribuidos y Resiliencia]]
- [[22-DEVELOPMENT/22 - Elysia y Bun Avanzado|22 - Elysia y Bun Avanzado]]
- [[22-DEVELOPMENT/23 - Frontend Avanzado|23 - Frontend Avanzado]]
- [[22-DEVELOPMENT/24 - AppSec Practico para Devs|24 - AppSec Practico para Devs]]
- [[22-DEVELOPMENT/25 - Testing Avanzado y Calidad|25 - Testing Avanzado y Calidad]]
- [[22-DEVELOPMENT/26 - Proyecto Guiado Capstone|26 - Proyecto Guiado Capstone]]
- [[22-DEVELOPMENT/27 - Git y Flujo Pro|27 - Git y Flujo Pro]]
- [[22-DEVELOPMENT/28 - Integraciones y Webhooks|28 - Integraciones y Webhooks]]
- [[22-DEVELOPMENT/29 - Pasarelas de Pago|29 - Pasarelas de Pago]]
- [[22-DEVELOPMENT/30 - Verificacion por Codigo y Token|30 - Verificacion por Codigo y Token]]
- [[22-DEVELOPMENT/31 - Enviadores de Correo y Plantillas|31 - Enviadores de Correo y Plantillas]]
- [[22-DEVELOPMENT/32 - Integraciones SaaS y APIs Externas|32 - Integraciones SaaS y APIs Externas]]
- [[22-DEVELOPMENT/33 - Busqueda Mapas Storage y Analytics|33 - Busqueda Mapas Storage y Analytics]]
- [[22-DEVELOPMENT/34 - IA en tu Stack|34 - IA en tu Stack]]
- [[22-DEVELOPMENT/35 - SMTP Propio y Relay a Cualquier Dominio|35 - SMTP Propio y Relay a Cualquier Dominio]]
- [[22-DEVELOPMENT/36 - Bases desde Cero Bun TypeScript Elysia|36 - Bases desde Cero Bun TypeScript Elysia]]
- [[22-DEVELOPMENT/37 - Bases Mongo Prisma y Frontend|37 - Bases Mongo Prisma y Frontend]]
- [[22-DEVELOPMENT/38 - Verificacion de Base Sana|38 - Verificacion de Base Sana]]

## 16 - Setup y Servicios (infra + integraciones)

- [[16-SETUP-Y-SERVICIOS/01 - Servidor Linux desde Cero|01 - Servidor Linux desde Cero]]
- [[16-SETUP-Y-SERVICIOS/02 - Docker y Compose a Fondo|02 - Docker y Compose a Fondo]]
- [[16-SETUP-Y-SERVICIOS/03 - Reverse Proxy TLS y Dominios|03 - Reverse Proxy TLS y Dominios]]
- [[16-SETUP-Y-SERVICIOS/04 - Backups 3-2-1 y Recuperacion|04 - Backups 3-2-1 y Recuperación]]
- [[16-SETUP-Y-SERVICIOS/05 - Monitoreo Alertas y Observabilidad|05 - Monitoreo, Alertas y Observabilidad]]
- [[16-SETUP-Y-SERVICIOS/06 - Colas Workers y Tareas Programadas|06 - Colas, Workers y Tareas Programadas]]
- [[16-SETUP-Y-SERVICIOS/07 - Mensajeria y Bots|07 - Mensajería y Bots]]
- [[16-SETUP-Y-SERVICIOS/08 - Domotica MQTT y Home Assistant|08 - Domótica: MQTT y Home Assistant]]
- [[16-SETUP-Y-SERVICIOS/09 - Self-Hosting de Servicios|09 - Self-Hosting de Servicios]]
- [[16-SETUP-Y-SERVICIOS/10 - Acceso Remoto Seguro|10 - Acceso Remoto Seguro]]

## 17 - Active Directory

- [[17-ACTIVE-DIRECTORY/01 - AD Attack Path|01 - AD Attack Path]]

## 18 - Cloud

- [[18-CLOUD/01 - Cloud Pentesting AWS Azure GCP|01 - Cloud Pentesting AWS Azure GCP]]

## 19 - Exploit Dev

- [[19-EXPLOIT-DEV/01 - Binary Exploitation y Fuzzing|01 - Binary Exploitation y Fuzzing]]

## 20 - Malware y DFIR

- [[20-MALWARE-DFIR/01 - Malware Analysis Lab|01 - Malware Analysis Lab]]
- [[20-MALWARE-DFIR/02 - DFIR Triage y Respuesta|02 - DFIR Triage y Respuesta]]

## 21 - Red Team

- [[21-RED-TEAM/01 - Phishing Autorizado|01 - Phishing Autorizado]]

## 24 - Comandos (Kali / Arch / Shell / Red / Windows)

- [[24-COMANDS/README|24 - COMANDS (índice + explicación de cada comando)]]
- [[24-COMANDS/01 - Kali Linux Esencial|01 - Kali Linux Esencial]]
- [[24-COMANDS/02 - Arch Linux y Pacman|02 - Arch Linux y Pacman]]
- [[24-COMANDS/03 - Bash Zsh y One-Liners|03 - Bash Zsh y One-Liners]]
- [[24-COMANDS/04 - Red Networking y Tunneles|04 - Red Networking y Tunneles]]
- [[24-COMANDS/05 - Recon y Enumeracion|05 - Recon y Enumeración]]
- [[24-COMANDS/06 - Administracion Linux y Forense|06 - Administración Linux y Forense]]
- [[24-COMANDS/07 - Docker Git y Productividad|07 - Docker Git y Productividad]]
- [[24-COMANDS/08 - Contrasenas Hashes y Cracking|08 - Contraseñas, Hashes y Cracking]]
- [[24-COMANDS/09 - Windows y PowerShell|09 - Windows y PowerShell]]

## 25 - Servicios Vulnerables

- [[25-SERVICIOS-VULNERABLES/README|25 - SERVICIOS VULNERABLES (índice)]]
- [[25-SERVICIOS-VULNERABLES/01 - Tabla Maestra|01 - Tabla Maestra de Puertos, Versiones y CVEs]]
- [[25-SERVICIOS-VULNERABLES/02 - FTP SSH Telnet SMTP DNS|02 - FTP, SSH, Telnet, SMTP y DNS]]
- [[25-SERVICIOS-VULNERABLES/03 - SMB RDP VNC SNMP NFS|03 - SMB, RDP, VNC, SNMP y NFS]]
- [[25-SERVICIOS-VULNERABLES/04 - Bases de Datos y Cache|04 - Bases de Datos y Cachés]]
- [[25-SERVICIOS-VULNERABLES/05 - Web Servidores y Aplicaciones|05 - Web, Servidores y Aplicaciones]]
- [[25-SERVICIOS-VULNERABLES/06 - SSHole CVE-2026-123158 Alpine|06 - SSHole CVE-2026-123158 (Alpine, 300 caracteres)]]
- [[25-SERVICIOS-VULNERABLES/07 - Laboratorios y Verificacion|07 - Laboratorios y Verificación]]

## Proyectos no pentesting

- [[E-NODE/E-NODE - Main Idea|E-NODE - Main Idea]]
- [[E-NODE/Sistema de suscripciones|E-NODE - Sistema de suscripciones]]
- [[E-NODE/Planes disponibles|E-NODE - Planes disponibles]]

## Convenciones

- Placeholders: `TARGET`, `ATTACKER_IP`, `ATTACKER_PORT`, `USER`, `PASSWORD`, `DOMAIN`, `DC_IP`, `LHOST`, `LPORT`.
- Comandos ofensivos solo contra activos incluidos en scope.
- No pegues secrets reales en notas sincronizadas; usa `REDACTED`.
- Los ejemplos contra `uasd`, `confisa`, IPs reales o apps de terceros se tratan como notas de findings, no como autorización.
