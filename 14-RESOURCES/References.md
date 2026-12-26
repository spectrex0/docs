---
tags: [recursos, referencias, pentest, documentacion, enlaces]
---

# References

Fuentes oficiales y cheat sheets para contrastar todo lo del vault. **Solo lectura / documentación.**

## Metodologías y estándares

| Recurso | Para qué sirve |
|---|---|
| [OWASP Web Security Testing Guide (WSTG)](https://owasp.org/www-project-web-security-testing-guide/) | Metodología de testing web, la referencia base |
| [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) | Requisitos verificables de seguridad de aplicaciones |
| [OWASP Top 10](https://owasp.org/www-project-top-ten/) | Riesgos web más críticos |
| [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) | Guía de testing de seguridad de información |
| [PTES](http://www.pentest-standard.org/) | Fases de un pentest (pre-engagement → reporting) |
| [MITRE ATT&CK](https://attack.mitre.org/) | Tácticas y técnicas de adversarios; mapa para red team y detección |
| [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | CVEs **explotados activamente**: prioridad de parcheo |
| [NIST CVSS Calculator v3.1](https://nvd.nist.gov/vuln-metrics/cvss/v3-calculator) / v4.0 | Calcular y entender vectores CVSS ([[13-REPORTING/Severity and CVSS]]) |
| [CWE](https://cwe.mitre.org/) | Taxonomía de debilidades de software |

## Vulnerabilidades y exploitable services

| Recurso | Para qué sirve |
|---|---|
| [NVD](https://nvd.nist.gov/) / [CVE.org](https://www.cve.org/) | Bases oficiales de CVEs |
| [Exploit-DB](https://www.exploit-db.com/) / [Metasploit Modules](https://docs.metasploit.com/) | PoCs y módulos documentados (verificar siempre versión) |
| [GTFOBins](https://gtfobins.github.io/) | Cómo abusar de binarios Unix legítimos (SUID/sudo) |
| [LOLBAS](https://lolbas-project.github.io/) | Equivalente para binarios legítimos de Windows |
| [HackTricks](https://book.hacktricks.xyz/) | Enciclopedia práctica de Pentest/Red Team/CTF |
| [Alpine Security Advisories](https://alpinelinux.org/posts/) | Avisos oficiales, incluido [[25-SERVICIOS-VULNERABLES/06 - SSHole CVE-2026-123158 Alpine\|SSHole]] |
| [OpenSSH Release Notes](https://www.openssh.com/releasenotes.html) | Versiones corregidas de OpenSSH |

## Herramientas (documentación oficial)

| Herramienta | Documentación |
|---|---|
| Nmap | https://nmap.org/book/man.html |
| Metasploit | https://docs.metasploit.com/ |
| Burp Suite | https://portswigger.net/burp/documentation |
| PortSwigger Web Security Academy | https://portswigger.net/web-security (práctica web gratis) |
| HackTheBox Academy / TryHackMe | Laboratorios guiados |
| ffuf | https://github.com/ffuf/ffuf |
| Nuclei Templates | https://docs.projectdiscovery.io/docs/using-nuclei/ |
| Hashcat | https://hashcat.net/wiki/ |
| Impacket / NetExec | https://github.com/fortra/impacket · https://github.com/Pennyw0rth/NetExec |
| BloodHound | https://bloodhound.specterops.io/ |
| Pacu / Prowler / ScoutSuite | Auditoría ofensiva/defensiva de cloud |
| Volatility 3 / KAPE / Velociraptor | Forense de memoria y respuesta a incidentes |
| Sigma / YARA | Reglas de detección ([[20-MALWARE-DFIR/02 - DFIR Triage y Respuesta]]) |

## Wordlists y datos públicos

| Recurso | Para qué sirve |
|---|---|
| SecLists | https://github.com/danielmiessler/SecLists (diccionarios de dirs, subdominios, usuarios, passwords) |
| RockYou | Diccionario clásico incluido en Kali (`/usr/share/wordlists/rockyou.txt.gz`) |
| crt.sh | https://crt.sh (Certificate Transparency → subdominios pasivos) |
| Wayback Machine / urlscan.io | Versiones históricas y URLs indexadas |
| shodan.io / Censys | Inventario de activos expuestos (solo lectura, según scope) |

Ver [[24-COMANDS/README|24 - COMANDS]], [[25-SERVICIOS-VULNERABLES/README|25 - Servicios Vulnerables]] y [[00-INDEX/INDEX|INDEX]].
