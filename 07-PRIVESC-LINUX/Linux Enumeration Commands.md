---
tags: [pentest, privesc, linux, enumeracion, comandos]
---

# Linux Enumeration Commands

Recolección sistemática para [[07-PRIVESC-LINUX/Linux Privilege Escalation Checklist|Linux PrivEsc Checklist]].

## Usuarios, grupos y contexto

```sh
id; whoami; who; w; last -a | head -20
cat /etc/passwd; cat /etc/group
grep -E ':/bin/(ba|z|c|da)?sh' /etc/passwd     # usuarios con shell
awk -F: '$3==0 {print $1}' /etc/passwd         # cuentas UID 0
getent group sudo wheel admin docker lxd
sudo -l 2>/dev/null
sudo -V 2>/dev/null | head -5
```

## Sistema y kernel

```sh
uname -a; cat /proc/version; cat /etc/os-release; cat /etc/lsb-release
hostname; cat /etc/hostname; cat /etc/hosts
env; printenv; set | grep -iE 'pass|token|key|secret'
mount; findmnt; cat /proc/mounts
df -hT; lsblk
sysctl -a 2>/dev/null | grep -iE 'randomize_va_space|kernel.osrelease|abi'
dmesg 2>/dev/null | grep -iE 'linux version|sudo|seccomp'
```

## Permisos y archivos interesantes

```sh
find / -perm -u=s -type f 2>/dev/null          # SUID
find / -perm -g=s -type f 2>/dev/null          # SGID
getcap -r / 2>/dev/null                       # capabilities
find / -type f -perm -o=w ! -type l 2>/dev/null | grep -vE '^/(proc|sys|dev)' | head -80
find / -type d -perm -o=w 2>/dev/null | grep -vE '^/(proc|sys|dev)' | head -40
find / -name '*.pem' -o -name 'id_rsa*' -o -name '*.key' 2>/dev/null
find / \( -name '.env' -o -name 'wp-config.php' -o -name 'config.php' -o -name 'settings.py' -o -name '*.kdbx' -o -name '*.bf' \) 2>/dev/null
find /var/www /opt /srv /home -maxdepth 4 -type f 2>/dev/null | head -100
ls -la /root /home/* /tmp /var/tmp /opt /srv 2>/dev/null
```

## Secretos en historiales, configs y procesos

```sh
grep -RiE 'pass(word)?|secret|token|api[_-]?key|private' \
  ~/.bash_history ~/.zsh_history ~/.mysql_history /var/www /opt /etc 2>/dev/null | head -80
for p in $(ls /proc | grep -E '^[0-9]+$'); do
  [ -r /proc/$p/environ ] && tr '\0' '\n' < /proc/$p/environ | grep -iE 'pass|token|key' | sed "s/^/$p: /"
done 2>/dev/null
ps auxf
ps -eo user,pid,cmd | grep -iE 'root|sql|backup|script'
```

## Tareas programadas y servicios

```sh
crontab -l; ls -la /etc/cron*; cat /etc/crontab
for u in $(awk -F: '{print $1}' /etc/passwd); do crontab -l -u "$u" 2>/dev/null; done
systemctl list-timers --all
systemctl list-units --type=service --state=running
systemctl list-unit-files --type=service --state=enabled
ls -la /etc/systemd/system/ /lib/systemd/system/ | head -60
for f in /etc/systemd/system/*.service; do echo "== $f"; grep -E 'ExecStart|User|Group' "$f"; done 2>/dev/null
```

## Red y sudo / policies

```sh
ip -br a; ip r; ss -tulpn; cat /etc/resolv.conf
cat /etc/sudoers /etc/sudoers.d/* 2>/dev/null | grep -v '^#'
grep -rni 'NOPASSWD' /etc/sudoers* 2>/dev/null
cat /etc/pam.d/sudo /etc/pam.d/common-auth 2>/dev/null
```

## Automatic tools (solo en lab propio / autorizado)

```sh
# LinPEAS — recolección completa
curl -L https://github.com/carlospolop/PEASS-ng/releases/latest/download/linpeas.sh -o /tmp/linpeas.sh
chmod +x /tmp/linpeas.sh && /tmp/linpeas.sh -a > /tmp/linpeas.txt

# Linux Exploit Suggester (según versión de kernel)
python3 ./linux-exploit-suggester.py --report l.txt --kernel $(uname -r)

# pspy — observa procesos/cron sin privilegios (señal de root ejecutando cosas)
/tmp/pspy64 -p -s 100
```

> LinPEAS usa colores: **rojo/amarillo** = alta probabilidad de privesc; **verde** = información útil.

## Checklist de lectura rápida de salidas

- [ ] ¿Hay `(ALL) NOPASSWD` o binarios peligrosos en `sudo -l`?
- [ ] ¿Algún SUID/capability sobre `bash`, `find`, `python`, `perl`, `vim`, `tar`, `nmap`?
- [ ] ¿Algún script de root en cron es **escribible** por mi usuario o grupo?
- [ ] ¿Aparece un directorio writable en el `PATH` de un script root?
- [ ] ¿Hay contraseñas en `.env`, historial, `/proc/*/environ` o backups?
- [ ] ¿Pertenezco a `docker`, `lxd`, `adm`, `wheel`, `sudo`?

Ver [[07-PRIVESC-LINUX/Sudo Misconfigurations|Sudo]], [[07-PRIVESC-LINUX/SUID SGID Capabilities|SUID/Capabilities]] y [[07-PRIVESC-LINUX/Cron PATH Wildcards|Cron/PATH]].
