---
tags: [ctf, metodologia, writeups]
---

# Metodología por tipo de reto CTF

## General (aplica a todo)

1. Lee el reto completo: descripción, pistas, categoría, puntos, archivos.
2. Descarga y verifica los archivos: `file`, `sha256sum`, `strings`.
3. Corre el binario/servicio si es seguro (¡en sandbox si es pwn!).
4. Anota comandos y hallazgos mientras avanzas.
5. Flag típico: `flag{...}`, `HTB{...}`, `picoCTF{...}`.
6. Si te atascas 30+ min: mira una pista, luego un writeup - pero vuelve a hacerlo tú.

## Web

- Fuente de la página, `robots.txt`, comentarios HTML, headers (`curl -i`).
- Fuzz directorios/parámetros: `ffuf`, `gobuster` (ver [[02-ENUMERATION/WORDLIST ATTACK|Wordlist Attack]]).
- Bugs comunes: SQLi, XSS, LFI, SSTI, SSRF, IDOR, JWT (`alg:none`, clave débil), deserialización, upload bypass.
- Cookie/ID sospechosos: base64, JWT (`jwt.io` o `hashcat -m 16500`), números secuenciales.
- Dev tools → Network: mira todas las peticiones que hace el front.

## Pwn / Binary

- `checksec`, ejercita el binario con inputs raros.
- `strings`, `objdump -d`, `ghidra` si es más grande.
- Offset con `cyclic`, leak, ROP (ver [[19-EXPLOIT-DEV/01 - Binary Exploitation y Fuzzing|Binary Exploitation]]).
- Si hay servicio remoto: `nc IP PUERTO` y tu exploit con `remote()`.

## Crypto

- Identifica el esquema por el enunciado y por los números (pistas: RSA, AES, XOR, base64, Vigenère).
- RSA débil: `e=3` (raíz cúbica), `n` factorizable (factordb.com), módulo común, Wiener.
- Herramientas: CyberChef, dcode.fr, `rsatool`/`RsaCtfTool`, `pycryptodome`, `sage` en Docker.
- XOR: `xortool`, prueba clave repetida y frecuencias.

## Forense

```sh
file reto.jpg && exiftool reto.jpg        # metadatos
binwalk -e reto.jpg                      # archivos escondidos
strings -n 8 reto.jpg | grep -i flag
zsteg reto.png                            # LSB en PNG
steghide extract -sf reto.jpg             # pide passphrase
```
- PCAP: Wireshark → `File → Export Objects`, filtros `http`, `ftp-data`, sigue streams.
- Memoria: Volatility (`vol -f mem.raw windows.pslist`).
- Disco: `mmls`, `fls`, `icat` (sleuthkit), Autopsy.

## Reversing

```sh
file bin && strings bin | head
ghidra            # decompilado guiado
gdb -q ./bin      # ejecución paso a paso
ltrace ./bin      # llamadas a librerías
strace ./bin      # syscalls
```
- Busca `strcmp`/comparaciones con la flag, o inputs que cambian el flujo.
- Android: `jadx-gui app.apk` (ver [[11-MOBILE/Android Reverse Engineering|Android RE]]).

## Misc / OSINT

- OSINT: metadatos, wayback machine, google dorks, `whois`, `exiftool`, redes sociales del autor (con cuidado).
- Esotéricos: brainfuck, esolangs → intérprete online.
- QR/barras: `zbarimg`, `qrdecode`.
- Audio: Audacity (espectrograma), Sonic Visualiser, `morse`.
- Archivos raros: `file`, `xxd`, magic bytes.

## Cuándo usar writeups

- Después de intentarlo de verdad: 45-60 min atascado.
- Lee solo la parte que necesitas (herramienta o concepto), no la flag.
- Reproduce el ataque tú mismo y anota por qué funcionó.

## Preparación

Ten listo: Kali/Parrot, CyberChef local, pwntools, ghidra, Wireshark, Volatility, john/hashcat, wordlists (SecLists). Y un buen alias de `nmap -Pn -sV -p-`.
