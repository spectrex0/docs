---
tags: [pentest, laboratorio, checklist, mitigacion, autorizacion]
---

# 07 - Laboratorios, Verificación y Mitigación

Cómo practicar todo este catálogo de forma **segura y legal**, verificar antes de lanzar exploits y cerrar el ejercicio limpiamente.

## 1. Dónde practicar (scope propio / plataformas legítimas)

| Entorno | Qué cubre |
|---|---|
| **Metasploitable 2/3** (VM aislada) | vsftpd 2.3.4, Samba 3.0.20, UnrealIRCd 3.2.8.1, distcc 2.18.3, RealVNC 4.1.1, Tomcat, PHPMyAdmin, MySQL |
| **DVWA / Juice Shop / WebGoat** | Web: SQLi, XSS, LFI, SSRF, JWT, auth |
| **HackTheBox / TryHackMe / VulnHub** | Cajas con servicios vulnerables reales, siempre en red aislada del provider |
| **Docker local (`--network none` o bridge interna)** | Redis, MongoDB, Alpine sshole, CouchDB, Elasticsearch, Jenkins |
| **VM con snapshot** | EternalBlue, BlueKeep, SMBGhost, regreSSHion, kernel exploits |

Aislamiento mínimo obligatorio en local:

```sh
# Red interna sin salida a Internet ni a tu LAN real
VBoxManage modifyvm "TARGET" --nic1 intnet --intnet1 lab-net
# o Docker
docker network create --internal lab-net
docker network inspect lab-net
```

## 2. Checklist ANTES de explotar

- [ ] **Autorización por escrito** y scope explícito (IPs, puertos, ventanas de tiempo, exclusiones).
- [ ] **Red aislada** / snapshot de VM / contenedor desechable.
- [ ] Versión del servicio confirmada por banner (`nmap -sV`, `curl -I`, `ssh -vvv`).
- [ ] **Precondiciones** del CVE verificadas (auth, config, OS, arquitectura, salt, etc.).
- [ ] Entendido el **impacto** (RCE vs DoS: EternalBlue/SMBGhost/BlueKeep pueden tumbar el host).
- [ ] Listener listo (`nc -lvnp 4444` / `msfconsole` `multi/handler`).
- [ ] Registro de evidencia: hora, comando, salida, hash de capturas.
- [ ] Plan de **reversión** (snapshot, `docker compose down`, restaurar config).

## 3. Plantilla de hallazgo (para el reporte)

```markdown
### [Título] — CVE-YYYY-NNNNN
- **Activo:** TARGET_IP:puerto
- **Servicio / versión:** vsftpd 2.3.4
- **Severidad:** Crítica (CVSS 10.0 / ajustada según contexto)
- **Precondiciones:** acceso al puerto 21 sin autenticación
- **Evidencia:** banner `220 (vsFTPd 2.3.4)` + `nc TARGET 6200` → `uid=0(root)`
- **Impacto:** RCE sin autenticar como root
- **Mitigación:** actualizar a vsftpd ≥ 3.0.5, bloquear 21/6200, migrar a SFTP
- **Estado:** parcheado / pendiente / aceptado por el cliente
```

## 4. Verificación post-explotación (lab)

```sh
id; whoami; hostname; uname -a
ip -br a; cat /etc/os-release
cat /etc/shadow | head -5                 # solo en lab propio
ss -tulpn | head -20
```

## 5. Limpieza DESPUÉS del ejercicio

```sh
# En la máquina comprometida (lab propio): borrar lo que subiste
rm -f /tmp/shell.elf /tmp/shell.exe /tmp/shell.jsp /tmp/exp.so /tmp/key.pub
# Eliminar usuarios / claves / tareas creadas para la prueba
userdel -r labuser
sed -i '/ATTACKER/d' /root/.ssh/authorized_keys
crontab -l | grep -v 'ATTACKER' | crontab -

# En tu atacante
rm -f loot/TARGET/* capture.pcap
history -c
docker compose down -v && docker network rm lab-net
```

## 6. Matriz rápida de mitigación por servicio

| Servicio | Acción prioritaria |
|---|---|
| FTP / Telnet | Migrar a SFTP/SSH; `anonymous_enable=NO`; chroot |
| OpenSSH (Alpine) | **Actualizar ≥ 10.6p2 + `rc-service sshd restart`**, o `PasswordAuthentication no` |
| OpenSSH (glibc) | Actualizar ≥ 9.8p1; `PasswordAuthentication no`, `PermitRootLogin no`, MFA |
| SMB | Parchear MS17-010, **deshabilitar SMBv1**, NLA, segmentar 445 |
| RDP | NLA obligatoria, parchear BlueKeep, MFA, restringir por VPN |
| SNMP | **SNMPv3 authPriv**, ACL de origen, no `public`/`private` |
| VNC | TLS + túnel SSH, contraseña larga, no exponer 5900 |
| Redis | `requirepass`, `protected-mode yes`, `bind 127.0.0.1`, renombrar `CONFIG`/`MODULE` |
| MongoDB / Elasticsearch / CouchDB | Autenticación habilitada + `bindIp` localhost + firewall |
| MySQL / PostgreSQL / MSSQL | Sin `trust`/sin `sa` débil, `secure_file_priv`, sin `xp_cmdshell` |
| Docker / K8s | Socket Unix o TLS mutuo, RBAC, `anonymous-auth=false` |
| Web / Middleware | Parcheo según CISA KEV, no exponer paneles de admin, egress filtering (Log4Shell) |

## 7. Referencias generales

- CISA Known Exploited Vulnerabilities (KEV): https://www.cve.org/ResourcesSupport/AllResources/CveServices/CveKev.html (catálogo oficial de CVEs explotados activamente)
- NVD: https://nvd.nist.gov/
- Exploit-DB: https://www.exploit-db.com/
- Metasploit modules: https://docs.metasploit.com/
- HackTricks: https://book.hacktricks.xyz/
- OWASP Testing Guide: https://owasp.org/www-project-web-security-testing-guide/

Ver [[00-INDEX/INDEX|INDEX]], [[24-COMANDS/README|24 - COMANDS]] y [[25-SERVICIOS-VULNERABLES/06 - SSHole CVE-2026-123158 Alpine|SSHole]].
