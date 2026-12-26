# React Native Bundle Reverse Engineering

Guía para extraer, inspeccionar, formatear y analizar archivos JavaScript minificados de aplicaciones Android.

## 1. Requisitos

Instala Node.js, npm, unzip y js-beautify.

### Arch Linux

```bash
sudo pacman -S nodejs npm unzip
```

### KALI LINUX
```bash
sudo apt install kali-tools-reverse-engineering
```

Instala js-beautify:

```bash
npm install -g js-beautify
```

Verifica la instalación:

```bash
node --version
npm --version
js-beautify --version
```

## 2. Preparar el directorio

Crea un directorio de trabajo:

```bash
mkdir -p ~/reverse-engineering/bundle
cd ~/reverse-engineering/bundle
```

Coloca tu archivo `index.android.bundle` dentro de este directorio.

## 3. Verificar el formato del bundle

Comprueba el tipo de archivo:

```bash
file index.android.bundle
```

Examina sus primeros bytes:

```bash
xxd -l 64 index.android.bundle
```

Examina el contenido inicial:

```bash
head -c 300 index.android.bundle
```

Si contiene código JavaScript, puedes continuar con js-beautify.

Si es bytecode Hermes, necesitarás una herramienta compatible con Hermes.

## 4. Convertir el bundle minificado a JavaScript

Ejecuta:

```bash
js-beautify index.android.bundle -o index.android.bundle.js
```

El resultado será:

```text
index.android.bundle
index.android.bundle.js
```

El archivo `.js` tendrá:

- Indentación.
- Saltos de línea.
- Bloques de código organizados.
- Expresiones más fáciles de inspeccionar.

**Importante:** Beautify solamente formatea el código. No recupera nombres originales de variables ni reconstruye el código fuente original.

## 5. Extraer el bundle directamente desde un APK

Si todavía tienes el APK:

```bash
mkdir -p ~/reverse-engineering/extracted
```

Extrae el bundle:

```bash
unzip -o app.apk 'assets/index.android.bundle' \
-d ~/reverse-engineering/extracted
```

Formatea el archivo:

```bash
js-beautify \
~/reverse-engineering/extracted/assets/index.android.bundle \
-o ~/reverse-engineering/extracted/index.android.bundle.js
```

## 6. Buscar endpoints y URLs

Buscar direcciones HTTP y HTTPS:

```bash
grep -nE 'https?://' index.android.bundle.js
```

Buscar rutas API:

```bash
grep -niE 'api/|graphql|endpoint|baseURL' index.android.bundle.js
```

Buscar referencias a autenticación:

```bash
grep -niE 'Authorization|Bearer|accessToken|refreshToken' index.android.bundle.js
```

Buscar configuraciones Firebase:

```bash
grep -niE 'firebase|firestore|googleapis|messagingSenderId' \
index.android.bundle.js
```

Buscar variables de entorno o configuraciones:

```bash
grep -niE 'process\.env|API_URL|BASE_URL|API_KEY' \
index.android.bundle.js
```

## 7. Buscar archivos Source Map

Los Source Maps pueden contener información útil para reconstruir la estructura original del código.

Busca archivos `.map`:

```bash
find ~/reverse-engineering -type f -name '*.map'
```

Busca referencias a Source Maps dentro del bundle:

```bash
grep -aoE 'sourceMappingURL=[^[:space:]]+' \
index.android.bundle
```

Si existe un Source Map, comprueba si contiene código original:

```bash
grep -o '"sourcesContent"' index.android.bundle.map
```

Si existe `sourcesContent`, el mapa podría incluir el contenido original de los archivos fuente.

## 8. Inspeccionar el JavaScript

Buscar funciones:

```bash
grep -nE 'function |=>|async ' index.android.bundle.js
```

Buscar componentes React:

```bash
grep -niE 'React\.createElement|createElement|useState|useEffect' \
index.android.bundle.js
```

Buscar almacenamiento local:

```bash
grep -niE 'AsyncStorage|SecureStore|localStorage' \
index.android.bundle.js
```

Buscar navegación:

```bash
grep -niE 'NavigationContainer|createStackNavigator|navigate\(' \
index.android.bundle.js
```

## 9. Analizar el tamaño del archivo

```bash
du -h index.android.bundle
wc -l index.android.bundle.js
```

## 10. Estructura final

```text
reverse-engineering/
└── bundle/
    ├── index.android.bundle
    └── index.android.bundle.js
```

## 11. Comando completo automatizado

Si el archivo ya está en el directorio actual:

```bash
mkdir -p output

file index.android.bundle

js-beautify index.android.bundle \
-o output/index.android.bundle.js

echo "Bundle procesado:"
ls -lh index.android.bundle output/index.android.bundle.js
```

## 12. Limitaciones

- Beautify no desminifica semánticamente el código.
- Los nombres originales de variables pueden haberse perdido durante la compilación.
- Un bundle Hermes no es JavaScript minificado convencional.
- Los Source Maps pueden facilitar la recuperación del código fuente, pero no siempre están disponibles.
- No todos los bundles contienen URLs o configuraciones en texto plano.

## Referencias

- js-beautify: https://github.com/beautifier/js-beautify
- React Native: https://reactnative.dev/
- Hermes: https://hermesengine.dev/
- Source Maps: https://tc39.es/source-map/

---


