---
tags: [pentest, privesc, linux, checklist, post-explotacion]
---

# Linux Privilege Escalation - Checklist

> Solo en **máquinas propias, CTFs o alcance autorizado**. Orden mental: primero enumerar, luego identificar la vía más simple, y al final limpiar.

## Flujo de 5 minutos (siempre en este orden)

```sh
id; whoami; hostname; uname -a; cat /etc/os-release
sudo -l 2>/dev/null
find / -perm -4000 -type f 2>/dev/null
find / -type f -perm -o=w ! -type l 2>/dev/null | head
crontab -l; ls -la /etc/cron*; cat /etc/crontab
systemctl list-timers --all
getcap -r / 2>/dev/null
cat /etc/passwd | grep -E ':/bin/(ba|z|c)?sh'
```

## Árbol de decisión

```text
¿Eres root? ── sí ──► terminar / post-ex
      │ no
      ├─ sudo -l con NOPASSWD o binario explotable? ──► [[Sudo Misconfigurations]]
      ├─ SUID/SGID o capabilities peligrosas?        ──► [[SUID SGID Capabilities]]
      ├─ Cron / systemd timer con script editable?   ──► [[Cron PATH Wildcards]]
      ├─ Contraseñas/keys en configs, history, env?  ──► [[Linux Enumeration Commands]]
      ├─ Servicio o software vulnerable (versión)?   ──► [[25-SERVICIOS-VULNERABLES/01 - Tabla Maestra]]
      └─ Kernel antiguo con CVE público?             ──► [[Kernel Exploits]] (último recurso)
```

## Quick wins por probabilidad

| # | Vector | Hallazgo típico | Impacto |
|---|---|---|---|
| 1 | `sudo -l` | `(ALL) NOPASSWD: /usr/bin/find`, `vim`, `less`, `python3` | root inmediato |
| 2 | SUID | `/usr/bin/find`, `/bin/bash`, `nmap` (old), `pkexec` | root |
| 3 | Capabilities | `cap_setuid=ep` en `python3.11`, `perl`, `tar` | root |
| 4 | Cron writable | `/etc/cron.d/*` o script invocado con `rw` | root |
| 5 | PATH hijack | script root sin ruta absoluta + directorio writable | root |
| 6 | Wildcard injection | `tar *`, `rsync *`, `chown *` en cron | root |
| 7 | Secretos en claro | `.env`, `wp-config.php`, `~/.bash_history`, `/proc/*/environ` | usuario/root |
| 8 | `ld.so.preload` / `.bashrc` | escritura en `/etc/ld.so.preload` | root |
| 9 | Docker / lxd / kvm | usuario en grupo `docker`/`lxd` | root |
| 10 | Kernel CVE | `uname -r` antiguo | root (riesgo de crash) |

## Plantilla de notas durante el ejercicio

```markdown
- Usuario inicial: USER (uid=1001)
- OS / kernel: Ubuntu 22.04 / 5.15.0-25-generic
- Vector elegido: sudo -l → /usr/bin/less con NOPASSWD
- Comando de privesc: sudo less /etc/hosts → !/bin/sh
- Evidencia: id → uid=0(root)
- Mitigación: quitar NOPASSWD, restringir sudoers, parchear
```

## Reglas de oro

- **No escalation de miedo:** un kernel exploit puede tumbar el host; dejarlo para el final.
- Si ya eres root, **documenta** y pasa a [[06-POST-EXPLOITATION/Credential Dumping y Pivoting|Credential Dumping y Pivoting]].
- Nunca dejes persistencia ni archivos en un engagement real sin autorización explícita (ver [[06-POST-EXPLOITATION/Cleanup and Remediation|Cleanup]]).
- En CTF: lee `/root/flag.txt` o la flag acordada y detente.

Ver: [[07-PRIVESC-LINUX/Linux Enumeration Commands|Enumeration Commands]], [[07-PRIVESC-LINUX/SUID SGID Capabilities|SUID / Capabilities]], [[07-PRIVESC-LINUX/Sudo Misconfigurations|Sudo]], [[07-PRIVESC-LINUX/Cron PATH Wildcards|Cron / PATH]], [[07-PRIVESC-LINUX/Kernel Exploits|Kernel Exploits]].
