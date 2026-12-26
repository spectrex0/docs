---
tags: [recon, enumeration, nmap, ffuf, pentest, comandos]
---

# 05 - Recon y Enumeracion

Plantillas de reconocimiento y enumeración para **laboratorios, CTFs y auditorías con autorización por escrito**. Nunca escanear activos fuera de scope.

## Metodología express

```
1. Descubrimiento de hosts  → nmap -sn / masscan
2. Puertos y versiones      → nmap -sC -sV -O --version-light
3. Vulnerabilidades known   → nmap --script vuln / nuclei
4. Web: vhosts, dirs, tech  → ffuf / feroxbuster / whatweb / httpx
5. Servicios específicos    → SMB, LDAP, SNMP, SMTP, DB...
6. Contraseñas / hashes     → hydra / john / hashcat (con permiso)
7. Explotación documentada  → [[25-SERVICIOS-VULNERABLES/README]]
```

## Nmap: plantillas base

```sh
# Descubrimiento
nmap -sn 10.10.10.0/24
nmap -sn -PR 192.168.1.0/24          # ARP (LAN local, más fiable)
nmap -Pn TARGET                      # sin ping (firewall ICMP)
nmap -p- --min-rate 10000 -oN all-ports.txt TARGET   # todos los puertos

# Recon completo (el más usado)
nmap -sC -sV -O -oA recon TARGET
nmap -sC -sV -p 1-65535 --min-rate 5000 -oA full TARGET
nmap -A -T4 TARGET                   # agresivo: OS, scripts, traceroute
nmap -sV --version-intensity 9 -p 21,22,80,443 TARGET

# Stealth / evasión básica (solo en lab)
nmap -sS -T2 --scan-delay 1s -f TARGET
nmap -D RND:10 -sS TARGET
nmap --source-port 53 -sS TARGET

# UDP (lento)
nmap -sU --top-ports 100 -sV TARGET
nmap -sU -p 53,67,68,111,123,137,138,161,500,1900 TARGET

# Guardar en todos los formatos
nmap -oA salida TARGET               # .nmap .gnmap .xml
xsltproc /usr/share/nmap/nmap.xsl salida.xml -o salida.html
```

## Nmap NSE: scripts más útiles

```sh
nmap --script safe TARGET
nmap --script vuln TARGET
nmap --script auth TARGET
nmap --script default,safe,discovery TARGET

# Por servicio
nmap -p 21 --script ftp-anon,ftp-bounce,ftp-syst TARGET
nmap -p 22 --script ssh2-enum-algos,ssh-hostkey,ssh-auth-methods TARGET
nmap -p 80,443 --script http-title,http-headers,http-robots.txt,http-methods,http-enum TARGET
nmap -p 80 --script http-vuln-cve2017-5638,http-shellshock TARGET
nmap -p 445 --script smb-os-discovery,smb-security-mode,smb-enum-shares,smb-enum-users TARGET
nmap -p 445 --script smb-vuln-ms17-010,smb-vuln-ms08-067,smb-vuln-cve2009-3103 TARGET
nmap -p 139,445 --script smb-brute --script-args userdb=users.txt,passdb=pass.txt TARGET
nmap -p 161 --script snmp-brute,snmp-sysdescr,snmp-win32-services TARGET
nmap -p 3306 --script mysql-info,mysql-enum,mysql-brute TARGET
nmap -p 5432 --script pgsql-brute TARGET
nmap -p 27017 --script mongodb-info,mongodb-databases TARGET
nmap -p 6379 --script redis-info TARGET
nmap -p 3389 --script rdp-enum-encryption,rdp-vuln-ms12-020 TARGET
ls /usr/share/nmap/scripts/ | grep -E 'vuln|brute|enum'
nmap --script-help smb-vuln-ms17-010
```

## Escaneo rápido de muchos hosts (masscan / naabu / rustscan)

```sh
masscan -p1-65535 10.10.0.0/16 --rate=10000 -oL ports.txt
naabu -host TARGET -top-ports 1000 -o /tmp/ports.txt
rustscan -a TARGET --ulimit 5000 -- -sC -sV
# Combinar masscan → nmap
masscan -p1-65535 TARGET --rate=1000 -oG masscan.gnmap
grep -oP '\d+/open' masscan.gnmap | cut -d/ -f1 | paste -sd, - | xargs -I{} nmap -sV -p {} TARGET
```

## Subdominios y DNS

```sh
subfinder -d DOMAIN -o subs.txt
amass enum -passive -d DOMAIN -o amass.txt
findomain -t DOMAIN -u findomain.txt
theHarvester -d DOMAIN -b all -l 500 -f harvest.html
crt.sh? → curl -s "https://crt.sh/?q=%25.DOMAIN&output=json" | jq -r '.[].name_value' | sort -u

# Resolución y toma de IPs
dnsx -l subs.txt -a -aaaa -cname -o resolved.txt
httpx -l subs.txt -title -tech-detect -status-code -o live.txt
cat subs.txt | dnsx -silent | httpx -silent | nuclei -t ~/nuclei-templates/

# Fuerza bruta de subdominios / vhosts
ffuf -u http://FUZZ.DOMAIN/ -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -mc 200,301,302
ffuf -u http://TARGET/ -H 'Host: FUZZ.DOMAIN' -w subs.txt -fs 0
gobuster vhost -u http://TARGET/ -w subs.txt --append-domain
dig @TARGET AXFR DOMAIN              # zona transferible
dnsrecon -d DOMAIN -t axfr,std,brt -D wordlist.txt
fierce -dns DOMAIN
```

## Descubrimiento web: directorios, archivos, parámetros

```sh
ffuf -u http://TARGET/FUZZ -w /usr/share/wordlists/dirb/common.txt -mc 200,204,301,302,403 -recursion
ffuf -u http://TARGET/FUZZ -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt -fs 0
ffuf -u http://TARGET/index.FUZZ -w extensions.txt
ffuf -u 'http://TARGET/page?FUZZ=test' -w params.txt -fs 0
feroxbuster -u http://TARGET/ -w wordlist.txt -x php,html,txt,bak -d 2
gobuster dir -u http://TARGET/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,html,txt
dirsearch -u http://TARGET/ -e php,asp,js -i 200,301,302,403
# Tecnologías
whatweb -v http://TARGET/
wappalyzer? (extensión) → webanalyze -host http://TARGET/
curl -sI http://TARGET/
nikto -h http://TARGET/
nuclei -u http://TARGET/ -t cves/ -t vulnerabilities/ -severity medium,high,critical
```

## Enumeración SMB / Windows / AD

```sh
enum4linux-ng -A TARGET
smbclient -L //TARGET/ -N
smbclient //TARGET/share -U 'USER%PASSWORD' -c 'ls; get archivo'
rpcclient -U '' -N TARGET
rpcclient -U 'USER%PASSWORD' TARGET -c 'enumdomusers; getdompwinfo; querydominfo'
netexec smb TARGET -u users.txt -p pass.txt --shares
netexec smb TARGET -u USER -p PASSWORD -M enum_shares
crackmapexec smb 10.10.10.0/24 -u USER -p PASSWORD --users --groups --shares

# LDAP / AD
ldapsearch -x -H ldap://DC_IP -b 'DC=DOMAIN,DC=LOCAL' '(objectClass=user)' sAMAccountName
ldapsearch -LLL -x -H ldap://DC_IP -D 'USER@DOMAIN' -w 'PASSWORD' -b 'DC=DOMAIN,DC=LOCAL' '(objectClass=computer)' dNSHostName
kerbrute userenum -d DOMAIN --dc DC_IP users.txt
bloodhound-python -u USER -p PASSWORD -d DOMAIN -ns DC_IP -c All
certipy find -u USER@DOMAIN -p PASSWORD -dc-ip DC_IP -vulnerable -stdout
```

## SNMP / SMTP / FTP / SSH

```sh
snmpwalk -v2c -c public TARGET
snmpcheck -t TARGET -c public
onesixtyone -c community.txt TARGET
snmp-brute → nmap -p 161 --script snmp-brute TARGET

smtp-user-enum -M VRFY -U users.txt -t TARGET
nmap -p 25 --script smtp-enum-users TARGET
swaks --to USER@DOMAIN --server TARGET --ehlo test
ftp TARGET → anonymous / anonymous@
nmap -p 22 --script ssh-hostkey,ssh2-enum-algos TARGET
ssh -vvv USER@TARGET               # huellas, métodos auth
```

## Bases de datos y servicios comunes

```sh
mysql -h TARGET -u root -p
nmap -p 3306 --script mysql-info,mysql-empty-password,mysql-brute TARGET
psql -h TARGET -U postgres -d postgres
nmap -p 5432 --script pgsql-brute TARGET
redis-cli -h TARGET
redis-cli -h TARGET INFO
mongosh 'mongodb://TARGET:27017/'
curl -i http://TARGET:9200/_cat/indices?v      # Elasticsearch
curl -i http://TARGET:2375/version             # Docker API sin auth
curl -i http://TARGET:8080/manager/html        # Tomcat
```

## Fuerza bruta controlada (Hydra / FFuf)

```sh
hydra -l admin -P /usr/share/wordlists/rockyou.txt ssh://TARGET
hydra -L users.txt -P pass.txt ftp://TARGET
hydra -l admin -P pass.txt -s 22 -t 4 -W 2 ssh://TARGET   # ritmo bajo
hydra -l admin -P pass.txt http-post-form://TARGET/login:'user=^USER^&pass=^PASS^':Invalid
ffuf -u http://TARGET/login -X POST -d 'user=admin&pass=FUZZ' \
  -w /usr/share/wordlists/rockyou.txt -fs 0
```

## Wordlists y rutas útiles

```sh
/usr/share/wordlists/rockyou.txt
/usr/share/wordlists/dirb/common.txt
/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
/usr/share/seclists/Discovery/Web-Content/
/usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
/usr/share/seclists/Passwords/
/usr/share/nmap/scripts/
# Generar wordlist de un sitio (cewl)
cewl http://TARGET/ -d 3 -w site-words.txt
# Mutaciones (hashcat / cupp)
cupp -i
```

## Salida estructurada y notas

```sh
mkdir -p loot/TARGET
nmap -sC -sV -oA loot/TARGET/nmap TARGET
ffuf ... -o loot/TARGET/ffuf.json -of json
nuclei -u http://TARGET -o loot/TARGET/nuclei.txt
```

## ¿Para qué sirve cada comando?

### Nmap: flags y plantillas

| Comando / flag | Para qué sirve | Cuándo usarlo / detalle |
|---|---|---|
| `nmap -sn RED` | **Ping scan:** solo descubre hosts activos, sin escanear puertos | Primer paso para mapear una subred |
| `nmap -sn -PR RED` | Descubrimiento por **ARP** (capa 2) | Más fiable que ICMP en tu propia LAN |
| `nmap -Pn TARGET` | No hace ping: asume que el host está vivo | Cuando el firewall bloquea ICMP |
| `nmap -p- --min-rate 10000` | Escanea **todos** los 65535 puertos acelerando el envío | Antes de un `-sV` completo; `--min-rate` = paquetes/s mínimo |
| `nmap -sC -sV -O -oA recon` | Scripts por defecto + versión de servicios + detección de SO + salida en 3 formatos | **El escaneo estándar**; `-oA` genera `.nmap`, `.gnmap`, `.xml` |
| `nmap -A -T4` | Agresivo: OS, scripts, traceroute, versiones; `-T4` más rápido | Lab/CTF, más ruidoso |
| `nmap -sV --version-intensity 9` | Fuerza sondas de versión profundas | Cuando el banner es ambiguo (p. ej. `sshd` genérico) |
| `nmap -sS` / `-sT` / `-sU` | SYN (sigiloso, requiere root) / TCP connect (sin root, vía proxy) / UDP (lento) | `-sT` es obligatorio con `proxychains` |
| `nmap -f` / `--scan-delay 1s` / `-D RND:10` | Fragmenta paquetes / retrasa envío / señuelos | Evasión básica **solo en lab** |
| `nmap -p 1-65535 --script vuln` | Comprueba CVEs conocidos con NSE | Contrasta siempre con la versión real (falsos positivos) |
| `nmap --script safe` / `auth` / `default` | Categorías de scripts NSE: seguros / de autenticación / por defecto | `safe` no altera el servicio |
| `nmap --script ftp-anon,ftp-syst` | Prueba login anónimo y muestra SYSTEMType | Recon FTP |
| `nmap --script ssh-hostkey,ssh-auth-methods` | Huella de clave SSH y métodos de auth aceptados | Recon SSH, detectar password auth |
| `nmap --script http-title,http-headers,http-methods` | Título, cabeceras y métodos HTTP (PUT/DELETE…) | Recon web rápido, detectar CVE-2017-12615 |
| `nmap --script smb-os-discovery,smb-vuln-ms17-010` | SO vía SMB y comprobación de EternalBlue | [[25-SERVICIOS-VULNERABLES/03 - SMB RDP VNC SNMP NFS]] |
| `nmap --script snmp-brute,snmp-sysdescr` | Prueba comunidades SNMP y lee descripción del sistema | SNMP suele ser el mejor punto de entrada |
| `nmap --script <script> --script-args k=v` | Pasa argumentos a un NSE (wordlists, dominio…) | `dns-zone-transfer.domain=DOMAIN` |
| `nmap --script-help <script>` | Muestra ayuda y argumentos de un script | Antes de usar uno desconocido |
| `xsltproc nmap.xsl salida.xml -o salida.html` | Convierte el XML de Nmap a informe HTML legible | Entregar evidencia |
| `masscan -p1-65535 RED --rate=10000 -oL` | Escaneo de puertos **extremadamente rápido** (async) | Ranges grandes; afterwards confirmar con `-sV` |
| `naabu -host TARGET -top-ports 1000` | Descubrimiento de puertos en Go, fiable y rápido | Alternativa a masscan con menos falsos |
| `rustscan -a TARGET --ulimit 5000 -- -sC -sV` | Abre sockets masivamente y pasa puertos a Nmap | Un solo comando para puertos + versiones |

### Subdominios, DNS y HTTP

| Comando | Para qué sirve | Detalle |
|---|---|---|
| `subfinder -d DOMAIN` | Enumera subdominios por **fuentes pasivas** (certificados, bases de datos) | Sin tocar el objetivo |
| `amass enum -passive -d DOMAIN` | OSINT de subdominios y relaciones | `-passive` = sin consultas activas |
| `findomain -t DOMAIN` | Subdominios vía certificados CT y feeds | Muy rápido |
| `theHarvester -d DOMAIN -b all` | Correos, subdominios, hosts y empleados de fuentes públicas | OSINT / phishing autorizado |
| `curl https://crt.sh/?q=%25.DOMAIN&output=json \| jq` | Extrae subdominios de **Certificate Transparency** | Gratis y sin tocar el objetivo |
| `dnsx -l subs.txt -a -cname` | Resuelve una lista de subdominios a IPs y CNAMEs | Filtra los que existen |
| `httpx -l subs.txt -title -tech-detect -status-code` | Comprueba qué hosts responden HTTP(S), título y tecnologías | De lista de nombres a hosts vivos |
| `ffuf -u http://FUZZ.DOMAIN/ -w ...` | Fuerza bruta de subdominios o vhosts con `FUZZ` | `-fs 0` filtra respuestas de tamaño 0 |
| `ffuf -u http://TARGET/ -H 'Host: FUZZ.DOMAIN' -fs 0` | Descubre **virtual hosts** por cabecera Host | Muy útil cuando una IP sirve varios sitios |
| `gobuster vhost --append-domain` | Alternativa a ffuf para vhosts | Añade `.DOMAIN` automáticamente |
| `dig @TARGET AXFR DOMAIN` | Intenta transferencia de zona DNS | Si funciona, revela toda la zona |
| `dnsrecon -d DOMAIN -t axfr,std,brt` | Enumera zona, registros y fuerza bruta | `-D` wordlist |
| `fierce -dns DOMAIN` | Enumeración de DNS y zonas | Clásico |
| `ffuf -u http://TARGET/FUZZ -mc 200,301,302,403 -recursion` | Fuzz de directorios/archivos con códigos HTTP concretos | `-mc all -fs 0` para ver todo menos tamaño 0 |
| `ffuf -u '.../page?FUZZ=test' -w params.txt` | Descubre **parámetros** ocultos | Clave para encontrar SQLi/IDOR/LFI |
| `feroxbuster -u ... -x php,html,txt -d 2` | Descubrimiento de contenido recursivo con extensiones | Rápido, escrito en Rust |
| `gobuster dir` / `dirsearch` | Alternativas clásicas de descubrimiento de directorios | `-x` extensiones, `-i` códigos |
| `whatweb -v` / `wappalyzer` | Huella de tecnologías (CMS, framework, servidor, JS) | Antes de buscar CVEs específicos |
| `nikto -h http://TARGET/` | Escáner web clásico: archivos peligrosos, configs, CVEs viejos | Ruidoso pero útil en labs |
| `nuclei -u ... -t cves/ -severity medium,high,critical` | Plantillas YAML de vulnerabilidades y exposiciones | `nuclei -update-templates` para mantenerlas |
| `cewl http://TARGET/ -d 3 -w words.txt` | Genera wordlist a partir de las palabras del propio sitio | Contraseñas/parámetros contextuales |

### Enumeración por servicio y wordlists

| Comando | Para qué sirve | Detalle |
|---|---|---|
| `enum4linux-ng -A TARGET` | Enumera usuarios, grupos, shares, política de password y SO vía SMB/LDAP | Alternativa moderna a `enum4linux` |
| `smbclient -L //TARGET/ -N` / `//TARGET/share -U` | Lista recursos compartidos / accede a un share | `-N` sin contraseña, `-c 'ls; get ...'` no interactivo |
| `rpcclient -U '' -N TARGET -c 'enumdomusers'` | Consulta RPC de SAM (usuarios, dominio) con sesión nula | Windows/DC mal configurados |
| `netexec smb TARGET --shares --users --groups` | Enumeración y auth masiva de SMB | `nxc` es el nombre moderno de `crackmapexec` |
| `ldapsearch -x -H ldap://IP -b 'DC=...' '(objectClass=user)'` | Consulta LDAP anónima o autenticada (`-D`/`-w`) | Enumerar usuarios, grupos, SPNs |
| `kerbrute userenum -d DOMAIN --dc IP users.txt` | Valida usuarios por Kerberos **sin generar eventos 4625** | Precursor de AS-REP/Spraying |
| `bloodhound-python -u ... -p ... -d DOMAIN -ns IP -c All` | Recolecta datos del AD para grafos de rutas de ataque | [[17-ACTIVE-DIRECTORY/01 - AD Attack Path]] |
| `certipy find -vulnerable -stdout` | Enumera plantillas de certificados AD CS vulnerables | AD CS / ESC1–ESC8 |
| `snmpwalk -v2c -c public TARGET` | Recorre el árbol MIB con la comunidad dada | Revela usuarios, procesos, interfaces, rutas |
| `onesixtyone -c community.txt TARGET` | Prueba comunidades SNMP comunes | Rápido |
| `smtp-user-enum -M VRFY\|EXPN -U users.txt -t TARGET` | Valida buzones por comandos SMTP | `swaks` para probar relay |
| `redis-cli -h TARGET INFO` / `mongosh --host TARGET` | Enumera Redis / MongoDB sin autenticar | [[25-SERVICIOS-VULNERABLES/04 - Bases de Datos y Cache]] |
| `hydra -l USER -P pass.txt ssh://TARGET` | Fuerza bruta de login controlada | `-t` hilos, `-W` espera, `-f` parar al acertar (bajo permiso) |
| `ffuf -X POST -d 'user=admin&pass=FUZZ' -fs 0` | Fuerza bruta de formularios web | Identificar primero la respuesta de fallo para filtrar |

Ver [[25-SERVICIOS-VULNERABLES/01 - Tabla Maestra|Tabla Maestra de Servicios Vulnerables]] y [[24-COMANDS/08 - Contrasenas Hashes y Cracking|Contrasenas y Hashes]].
