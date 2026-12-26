---
tags: [pentest, web, api, rest, graphql, owasp]
---

# API Testing (REST / GraphQL / gRPC)

Metodología y comandos para auditar APIs. **Solo contra APIs propias, CTF o scope autorizado.**

## 1. Descubrir superficie

| Comando | Para qué sirve |
|---|---|
| `curl -s http://TARGET/openapi.json \| jq .` / `/swagger.json` / `/api-docs` | Lee la especificación OpenAPI/Swagger: todos los endpoints y parámetros |
| `ffuf -u http://TARGET/api/FUZZ -w endpoints.txt -mc 200,401,403,500` | Descubre endpoints no documentados |
| `curl -i -X OPTIONS http://TARGET/api/users` | Muestra métodos permitidos (`Allow:`) |
| `curl -s http://TARGET/graphql` | Detecta GraphQL (también `/gql`, `/v1/graphql`) |
| `curl -s http://TARGET/.well-known/...` / `robots.txt` | Pistas de rutas y versiones |
| Burp → *Proxy / Target / Sitemap* + *Param Miner* | Reconstruye el mapa desde el tráfico del front |

## 2. Métodos, versiones y autorización

```sh
# Para qué sirve: probar métodos no esperados sobre un recurso
for m in GET POST PUT PATCH DELETE HEAD OPTIONS; do
  echo "== $m"; curl -s -o /dev/null -w '%{http_code}\n' -X "$m" http://TARGET/api/users/1
done

# Para qué sirve: detectar BOLA/IDOR cambiando el ID y el token de usuario
curl -i -H 'Authorization: Bearer TOKEN_A' http://TARGET/api/users/1001
curl -i -H 'Authorization: Bearer TOKEN_A' http://TARGET/api/users/1002   # ¿acceso a otro usuario?

# Para qué sirve: comprobar que no hay acceso sin token ni elevación por rol
curl -i http://TARGET/api/admin/users
curl -i -H 'Authorization: Bearer TOKEN_USER' http://TARGET/api/admin/users
```

Pruebas clave según [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/):

| Código | Riesgo | Cómo probarlo |
|---|---|---|
| API1 | **BOLA/IDOR** | Cambiar ID de objeto con tu token válido |
| API2 | **Broken Authentication** | JWT (`alg:none`, HS256 débil, exp), credenciales, rate limit |
| API3 | **BOPLA** | Llamar endpoint de otro nivel de privilegio con token de usuario |
| API4 | **Unrestricted Resource Consumption** | Pagination sin límite, payloads gigantes, sin rate limit |
| API5 | **BFLA** | Métodos DELETE/PUT permitidos para usuarios normales |
| API6 | **Sensitive Business Flow** | Saltarse pasos (ej. pagar 0, aplicar cupón dos veces) |
| API7 | **SSRF** | Parámetros de URL/webhook → [[03-WEB/SSRF]] |
| API8 | **Security Misconfiguration** | CORS `*`, debug/stack traces, headers, versiones viejas |
| API9 | **Improper Inventory** | `/v1/`, `/beta/`, `/internal/` sin autenticar |
| API10 | **Unsafe Consumption** | La API consume servicios externos sin validar |

## 3. GraphQL

```sh
# Para qué sirve: introspeccionar el esquema (si está habilitada)
curl -s -X POST http://TARGET/graphql -H 'Content-Type: application/json' \
  -d '{"query":"{ __schema { queryType { fields { name } } } }"}' | jq .

# Para qué sirve: listar tipos y campos sensibles
curl -s -X POST http://TARGET/graphql -H 'Content-Type: application/json' \
  -d '{"query":"{ __type(name: \"User\") { fields { name type { name } } } }"}' | jq .

# Para qué sirve: probar batching (bypass de rate limit) y aliases
curl -s -X POST http://TARGET/graphql -H 'Content-Type: application/json' \
  -d '[{"query":"{users{id}}"},{"query":"{users{id}}"}]'
```
Herramientas: `graphqlmap`, `InQL` (Burp), `clairvoyance` (introspección ciega por sugerencias).

## 4. Fuzzing y payloads

```sh
# Para qué sirve: fuzz de parámetros JSON usando ffuf
ffuf -u http://TARGET/api/users -X POST -H 'Content-Type: application/json' \
  -d '{"user":"admin","pass":"FUZZ"}' -w rockyou.txt -fs 0

# Para qué sirve: probar inyección en parámetros numéricos/strings
curl -i 'http://TARGET/api/item/1%27%20OR%201=1--'      # SQLi → [[03-WEB/SQL Injection]]
curl -i 'http://TARGET/api/echo?name={{7*7}}'           # SSTI → [[03-WEB/SSTI]]
curl -i 'http://TARGET/api/file?f=../../etc/passwd'     # Path traversal
curl -i -H 'Origin: https://evil.example' http://TARGET/api/me   # CORS mal configurado
```

## 5. Defensa

```text
1. Autenticación y autorización **por objeto** en cada endpoint (nunca confiar en el ID opaco)
2. Esquema strict (OpenAPI / JSON Schema) y validación de tipos y tamaños
3. Rate limiting + pagination máxima + cuotas por usuario/IP
4. Deshabilitar introspección GraphQL y batching en producción, limitar profundidad de queries
5. CORS con allowlist, sin credenciales con "*", headers de seguridad y logging de accesos
```

Ver [[03-WEB/SQL Injection|SQLi]], [[03-WEB/JWT|JWT]], [[03-WEB/SSRF|SSRF]] y [[22-DEVELOPMENT/24 - AppSec Practico para Devs|AppSec]].
