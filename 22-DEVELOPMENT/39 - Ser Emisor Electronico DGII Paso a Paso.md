---
tags: [tokyo-blue/devstack, dgii, facturacion-electronica, ecf, republica-dominicana, legal]
created: 2026-12-10
---
# 39 — Ser Emisor Electrónico DGII paso a paso (y certificar ECF-NODE)

> [!abstract] Ruta completa: requisitos → certificado digital → solicitud → sets de pruebas → declaración jurada → certificación → e-NCF → producción, más los trucos para que pase rápido y bien a la primera.
> Fuentes oficiales al final. Lo marcado como **(práctica)** es recomendación de ingeniería, no cita normativa. Verifica avisos vigentes y valídalo con tu contador antes de firmar la declaración jurada.

## 0. Primero decide la vía (Ley 32-23, art. 12)

| Vía | Qué es | Cuándo conviene |
|---|---|---|
| **Facturador Gratuito (FG)** | Portal web de la DGII (`fg.dgii.gov.do`): digitas, firmas y envías factura a factura. Sin API. | Negocio pequeño (orientativo ≤150 facturas/mes), sin sistema propio. **Excluye** a Grandes Contribuyentes Nacionales. |
| **Sistema propio certificado** | Tu software (ECF-NODE) genera XML estándar, firma y se certifica por sets de pruebas. | Tu caso: emitir tus facturas desde ECF-NODE. |
| **Proveedor certificado** | Un tercero certificado emite por ti (190+ proveedores autorizados). | Si no quieres certificar software propio. |

> [!warning] Exclusividad FG ↔ sistema propio
> Para usar el FG **no debes haber sido autorizado a emitir e-CF por otra vía**, y viceversa. Un cliente que empiece con el FG no puede emitir además con sistema propio hasta cambiar de modalidad ante la DGII. No ofrezcas el FG como “integración” dentro de ECF-NODE: es un portal manual, no una API.

## 0.5 Antes de todo: obtener tu RNC (si no lo tienes)

> [!important] La distinción que ahorra tiempo
> - **Persona física**: tu RNC **es tu número de cédula** (11 dígitos); nadie te asigna un número nuevo. “Sacar el RNC” = **inscribirte como contribuyente** para activar tus obligaciones según tu actividad económica (CIIU).
> - **Persona jurídica** (SRL/SA/SAS): la DGII te asigna un **RNC de 9 dígitos** tras constituir la sociedad y registrarla.
> - **Registrados (RR-01)**: registro ocasional para un trámite puntual; **no** te habilita a emitir ni solicitar NCF. No lo confundas con inscripción de contribuyente.
> - Primero verifica si ya estás inscrito y tu estatus: [Consulta de RNC](https://dgii.gov.do/herramientas/consultas/Paginas/RNC.aspx). Trámite **gratuito** en todas las vías (Ley 11-92, art. 50).

### Persona física — en línea por la OFV (recomendado)

1. Entra a la [Oficina Virtual](https://dgii.gov.do/ofv/login.aspx) → menú **Inscripción y Actualización al RNC** → Tipo de Solicitud: **Inscripción al RNC** → **Persona Física**.
2. Digita tu **cédula sin guiones** → Siguiente. Completa cada sección (Datos Generales, Domicilio y Contacto, **Actividad Económica** con código CIIU — 1 actividad principal y hasta 5 secundarias) pulsando **Guardar Cambios** en cada una. Si aplica, marca *¿Desea acogerse al RST?*
3. Marca **Acepto los Términos y Condiciones** y la casilla **¿Desea crear Oficina Virtual?** (te crea el acceso OFV, que necesitarás para todo lo demás) → **Verificar y Continuar**.
4. Adjunta la **copia de la cédula de ambos lados (obligatoria)** y, según aplique: documento que justifique el domicilio declarado (contrato de alquiler notarizado, factura de servicio, etc.), certificado de nombre comercial ONAPI si lo posees, Certificado del Registro Mercantil si lo posees → **Procesar Cambios**.
5. Revisa el resumen, elige medio de contacto (teléfono/correo) → **Enviar** → inserta el código recibido → **Validar**.
6. Te enviarán un enlace para **imprimir el formulario, firmarlo y enviarlo a `incorporacion-rnc@dgii.gov.do` — tienes 30 días** (si no lo envías, la solicitud se desestima). El acta definitiva llega al buzón OFV/correo en ≤24 h tras enviarlo firmado, o la retiras en tu Administración Local.
7. Tiempos: presencial **inmediato** · virtual **24 horas** · con verificación de actividad económica **15 días laborables**.

**Presencial (alternativa):** deposita en Sede Central (CAC) o tu Administración Local: formulario **RC-01** llenado/firmado, copia de cédula de ambos lados, documento de domicilio, y los opcionales de arriba (ONAPI/Registro Mercantil); carta de autorización + cédula del autorizado si va un tercero (menores: tutor firma el RC-01).

> [!tip] Trucos RNC persona física
> - **Sin factura de servicio a tu nombre** (vives con familia, casa de un familiar, etc.): no dejes el domicilio vacío ni inventes un número de contrato. Adjunta en su lugar: (1) factura reciente de luz/agua/teléfono/internet **del titular de la vivienda** a esa dirección + (2) **carta firmada del titular** (con copia de su cédula) certificando que resides ahí + (3) tu copia de cédula. Como refuerzo, una carta de residencia de la junta de vecinos. Si el formulario no te exige el número de contrato de electricidad, déjalo en blanco y soporta el domicilio con esos adjuntos; si la OFV observa, llévalo presencial a tu Administración Local, que es donde estas alternativas se validan en persona. Nunca pongas el número de contrato de otra persona como si fuera tuyo.
> - El correo que pongas es **la vía de respuesta**: revísalo (ahí llega el enlace del formulario firmado y el acta).
> - Marca *¿Desea crear Oficina Virtual?* desde la inscripción: la necesitarás para Alta de NCF, certificado y solicitud de emisor.
> - Decide el **RST** en la sección de Actividad Económica con tu contador antes de enviar: cambiar de régimen después es otro trámite.

### Persona jurídica (SRL / SA / SAS)

1. **Constituye la sociedad**: elige y registra el nombre comercial (ONAPI), estatutos/acta constitutiva, **Registro Mercantil** en la Cámara de Comercio de tu provincia y paga el **impuesto por constitución de compañías** (monto según capital social autorizado; calcula con la [Calculadora de Constitución de Compañías](https://dgii.gov.do/herramientas/calculadoras/Paginas/Constitucion-de-Companias.aspx) — la autorización de pago tiene validez de 5 días). Todo esto junto se puede hacer por la ventanilla única **[formalizate.gob.do](https://formalizate.gob.do/)**.
2. **Inscríbela en el RNC**: OFV (Inscripción y Actualización al RNC → Persona Jurídica) o presencial (Administración Local/CAC). Formulario **RC-02** llenado y firmado (sellado no obligatorio) + anexos: copia del **Certificado de Registro Mercantil**, certificado de nombre comercial ONAPI si lo posee, cédula/pasaporte de los accionistas (acta de nacimiento si hay menores) y demás documentos de la ficha oficial (revísala el día del trámite).
3. La DGII te asigna el **RNC de 9 dígitos** y emite el Acta de Inscripción.

> [!tip] Trucos RNC persona jurídica
> - Verifica disponibilidad del nombre comercial en ONAPI **antes** de redactar estatutos.
> - El impuesto de constitución depende del **capital social autorizado**: no lo inflas sin necesidad; la calculadora oficial te da el monto exacto antes de pagar.

### 0.5.1 Persona física — qué pones en cada sección (formulario OFV)

> Los campos marcados con `*` son obligatorios y hay que pulsar **Guardar Cambios** al terminar cada sección. Nombres de secciones/campos según los instructivos oficiales de inscripción; el portal es la fuente final si algún rótulo cambia. La columna *Qué pones* es la guía práctica de llenado.

| Sección | Campo | Qué pones |
|---|---|---|
| Encabezado | Tipo de Solicitud | `Inscripción al RNC` |
| Encabezado | Inscripción al RNC | `Persona Física` |
| Encabezado | RNC/Cédula | Tu cédula de 11 dígitos **sin guiones** → Siguiente |
| Datos Generales | Identidad precargada desde la cédula/JCE | Verifica nombre exacto igual que en tu cédula; si algo viene mal, corrígelo antes de guardar |
| Datos Generales | Registro Mercantil (opcional) | Solo números, sin letras, si posees registro mercantil |
| Datos Generales | Nombre Comercial (opcional) | Solo si tienes nombre comercial registrado en ONAPI: la denominación **exacta del certificado**. Si no posees ninguno, déjalo vacío (no inventes uno) |
| Datos Generales | Expediente ONAPI (opcional) | Número de expediente si tienes nombre comercial registrado |
| Domicilio y Datos de Contacto | Provincia / Municipio / Sector | Dropdowns según tu domicilio real |
| Domicilio y Datos de Contacto | Calle y No. / Edificio / Apto. / Local | Tu dirección de habitación completa, tal como la puedas notificar |
| Domicilio y Datos de Contacto | No. de contrato de electricidad a tu nombre + compañía proveedora (Edeeste/Edenorte/EdESur) | El de tu factura de luz vigente, si lo tienes; es evidencia del domicilio |
| Domicilio y Datos de Contacto | Referencia Geográfica | Opcional: marca tu ubicación en el mapa |
| Domicilio y Datos de Contacto | Teléfono oficina / Móvil / Otro teléfono | El móvil debe recibir el código OTP de validación |
| Domicilio y Datos de Contacto | Correo electrónico | **El que revises a diario**: ahí llega la respuesta y el acta; un error aquí = trámite perdido |
| Domicilio y Datos de Contacto | ¿Desarrollas tu actividad en oficina o local? | Si sí, la marcas y se habilita la sección siguiente |
| Domicilio Oficina Local (condicional) | Mismos campos de domicilio | La dirección **donde trabajas** (negocio/oficina), no tu casa |
| Actividad Económica | Tipo de facturación que te corresponde | Qué tipos de comprobante emitirás: **Crédito Fiscal** (B01→E31: clientes empresa con RNC que sustentan ITBIS/gastos), **Consumidor Final** (B02→E32: ventas al público sin valor fiscal) o **ambos** si vendes a los dos tipos de cliente. Es la declaración de tu operación; la autorización de secuencias (Alta de NCF / rangos e-NCF) se pide después por tipo, y en cada venta eliges el tipo según el cliente |
| Actividad Económica | Actividad principal (CIIU) | **Nueva actividad económica** → busca en el catálogo CIIU tu actividad real → la agregas como primaria → *Agregar y Cerrar* |
| Actividad Económica | Actividades secundarias (hasta 5) | Repite el buscador CIIU con tu actividad; *Eliminar* quita una; puedes cambiar cuál es la primaria |
| Actividad Económica | Casilla RST | Solo si tu contador confirmó que calificas al Régimen Simplificado de Tributación |
| Actividad Económica | Obligaciones que se activarán | Léelas: el sistema te muestra tus deberes según las actividades elegidas |
| Otros Datos Registro | Correo y teléfono de contacto/notificación | Los mismos que recibirán el enlace para imprimir/firmar y el acta |
| Cierre | Acepto los Términos y Condiciones ✓ | Obligatorio para continuar |
| Cierre | ¿Desea crear Oficina Virtual? ✓ | Sí: te crea el acceso OFV que usarás en todo lo demás |
| Cierre | Adjuntos (Procesar Cambios) | Copia de cédula **ambos lados (obligatoria)** + documento de domicilio + ONAPI/Registro Mercantil si los posees (PDF/PNG/JPG) |
| Cierre | Resumen → medio de contacto → Enviar → código → Validar | El código llega al teléfono/correo que elegiste; sin validarlo no se procesa |
| Post-envío | Imprimir, firmar y enviar el formulario | A `incorporacion-rnc@dgii.gov.do` dentro de **30 días**; luego el acta llega en ≤24 h (buzón OFV/correo o retiro en Administración Local) |

En papel (presencial) el formulario es el **RC-01**: mismas secciones, llenado y firmado, depositado con los mismos documentos.

### 0.5.2 Persona jurídica — qué pones en cada sección (formulario OFV de Sociedades)

| Sección | Campo | Qué pones |
|---|---|---|
| Encabezado | Tipo de Solicitud / Inscripción al RNC | `Inscripción al RNC` → `Sociedades` → Siguiente (tipos: SRL, SA, SAS, EIRL, comanditas, nombre colectivo, accidental, empresa extranjera para fines comerciales) |
| Datos Generales | Razón social | El nombre legal completo de estatutos/Registro Mercantil, **con** el sufijo de la forma jurídica (ej.: `Tokyo Blue SRL`) |
| Datos Generales | Nombre Comercial | La denominación **exacta del certificado de ONAPI** (ej.: `Tokyo Blue`, normalmente sin el sufijo SRL/SA si así quedó registrada). Si aún no posees certificado ONAPI, déjalo vacío: es opcional en la DGII ("si lo posee") y puedes registrarlo en paralelo; nunca pongas un nombre distinto al del certificado |
| Datos Generales | No. Expediente ONAPI | El del certificado de nombre comercial, si lo posees |
| Datos Generales | Registro Mercantil | **Solo números**, sin letras, el del Certificado de Registro Mercantil |
| Datos Generales | Cámara de Comercio y Producción | La de la provincia del domicilio fiscal (alerta típica: si el domicilio es La Altagracia, la cámara es la de Higüey) |
| Domicilio y Datos de Contacto | Provincia / Municipio / Sector / Calle No. / Edificio / Apto. / Local | El domicilio social declarado en estatutos |
| Domicilio y Datos de Contacto | No. contrato de electricidad del solicitante + compañía proveedora | Evidencia del domicilio (factura de luz vigente) |
| Domicilio y Datos de Contacto | Referencia Geográfica | Opcional: ubicación en el mapa |
| Domicilio y Datos de Contacto | Teléfono oficina / Móvil / Otro teléfono | El móvil recibe el código de validación |
| Domicilio y Datos de Contacto | Correo electrónico | Debe guardar relación con la sociedad y **no estar ya registrado** en la base de la DGII; ahí llega la preaprobación (respuesta OFV: 3 días laborables) |
| Domicilio y Datos de Contacto | Página web | Tu web institucional, si la tienes |
| Datos de la Sociedad | Fecha de cierre | El cierre de ejercicio fiscal de los estatutos |
| Datos de la Sociedad | Conjunto económico | Sí/No: si la sociedad pertenece a un grupo económico que controla/financia a otras |
| Capital | Capital social | El monto registrado (el mismo del Registro Mercantil/estatutos; de ahí salió el impuesto de constitución) |
| Actividad Económica | Tipo de facturación + actividad primaria (CIIU) + hasta 5 secundarias | Tipo de facturación igual que persona física (Crédito Fiscal / Consumidor Final / ambos, según tu clientela). Actividades: *Nueva actividad económica* → catálogo CIIU → *Agregar y Cerrar* |
| Actividad Económica | Casilla RST | Solo si la sociedad califica y tu contador lo confirmó |
| Cierre | Acepto términos ✓ + ¿Desea crear Oficina Virtual? ✓ | La casilla OFV crea el acceso de la sociedad |
| Cierre | Adjuntos (PDF/PNG/JPG, según tipo de sociedad) | RC-02 firmado (el sistema lo genera para imprimir/firmar), Certificado de Registro Mercantil, nombre comercial ONAPI si lo posee, cédula de **todos** los accionistas ambos lados (pasaporte si extranjero sin cédula; acta de nacimiento si menor) |
| Post-envío | Preaprobación → imprimir/firmar → depositar | El formulario firmado lo deposita un accionista/socio mayoritario, miembro del consejo o representante legal apoderado en la Administración Local; **al momento de la visita se activa el RNC y entregan el acta** |
| Post-envío | Tiempos | OFV: 3 días laborables · Ventanilla única (formalizate.gob.do, solo EIRL/SRL): 3–7 · Presencial: 6 |

> [!warning] Freno típico en jurídicas
> Los accionistas deben estar **previamente registrados** en la DGII (tener cédula/RNC reconocido por el sistema); si un socio no aparece, la solicitud se detiene hasta que esa persona se inscriba. Inscríbelos primero **(práctica: hazlo antes de constituir)**.

### 0.5.3 Formularios que siguen después del RNC (campos conocidos)

| Formulario | Campos/secciones que pide |
|---|---|
| **Alta de NCF** (OFV) | La autorización de secuencias de comprobantes: el portal trabaja sobre tus datos básicos ya registrados; verifica en la ficha vigente del trámite los tipos/cantidades a autorizar antes de someterla |
| **FI-GDF-016 Solicitud para ser Emisor Electrónico** (OFV) | Datos del contribuyente y Datos del Representante (prellenados desde la OFV) |
| **Postulación en el Portal de Certificación** | Datos del contribuyente + Datos del Representante (prellenados) y **Datos del software**: Tipo de Registro (Emisor Electrónico), Tipo de Software (adquirido a proveedor externo o desarrollado por la empresa), datos del software y **URLs de servicios** (recepción e-CF, aprobación comercial, autenticación opcional) por ambiente |
| **FI-GDF-017 Proveedor de Servicios FE** | Requisitos documentales de §6 (políticas, bitácora, respaldos, web, soporte, contacto DGII) |

**Ejemplo aplicado — ECF-NODE (SaaS de facturación electrónica)**: actividad **primaria `729201` Diseño y desarrollo de software** (la plataforma); **secundaria `722001` Servicios de consultores en informática y suministros de programas de informática** (suscripciones/licencias, consultoría e implementación para clientes); si además hospedas/provees la infraestructura del servicio, agrega como secundaria la de **procesamiento de datos/hospedaje** que te devuelva la [consulta CIIU](https://dgii.gov.do/herramientas/consultas/Paginas/Consulta-Actividades-Economicas.aspx) (busca “procesamiento de datos”). Tipo de facturación: **Crédito Fiscal** (tus clientes son empresas que necesitan E31); **ambos** solo si también vendes al consumidor final (E32). En sociedades, estas actividades deben coincidir con el objeto social del Registro Mercantil. Verifica siempre el código vigente en la consulta antes de enviar: 1 primaria + hasta 5 secundarias; el orden no cambia tus obligaciones, pero declarar actividades que no ejerces (o ejercer sin declarar) sí trae problemas.

Fichas oficiales: [Persona Física](https://dgii.gov.do/servicios/Paginas/det-RNC-IncorporacionRNCPersFisicas.aspx) · [Sociedades SRL/SA/SAS](https://dgii.gov.do/servicios/Paginas/det-RNC-IncorpRNCSociedadesSRL.aspx) · [Formulario de incorporación (portal)](https://www.dgii.gov.do/OFV/RegistroNacionalContribuyentes/Solicitudes/FormularioIncorporacion.aspx) · [Catálogo completo RNC (PDF)](https://dgii.gov.do/servicios/Catlogos%20completos/RNC.pdf?csf=1&e=6pZ2jX) · [Guía RNC (PDF)](https://dgii.gov.do/publicacionesOficiales/bibliotecaVirtual/contribuyentes/rnc/Documents/Guia%202%20-%20(RNC).pdf)

## 1. Requisitos previos (todo esto ANTES de solicitar)

- [ ] **RNC inscrito y actualizado** (si no lo tienes, §0.5), y estar **al día** en obligaciones tributarias (una omisión/deuda frena la solicitud y también la verificación final).
- [ ] **Oficina Virtual (OFV)** activa, con dispositivo de seguridad (token, tarjeta de códigos o soft-token): [https://dgii.gov.do/ofv/login.aspx](https://dgii.gov.do/ofv/login.aspx)
- [ ] **Alta de NCF** (autorización para emitir comprobantes fiscales) vigente.
- [ ] **Representante/delegado vinculado al RNC** (socio, administrador, accionista, miembro, gestor fiduciario, socio gestor o Usuario Administrador de e-CF) con correo registrado en la DGII; acepta sus roles (Administrador, Firmante, Aprobador Comercial) en el buzón OFV. Instructivo: *Delegaciones de Roles de Facturación Electrónica*.
- [ ] **Certificado digital para procesos tributarios** a nombre de la **persona física** que firmará (no puede ser la empresa ni el contador), emitido por entidad autorizada por **INDOTEL** (Resolución 035-2020): Avansi/Viafirma, Cámara de Comercio de Santo Domingo (Digifirma), Novosit y otras del listado oficial. El certificado gratuito de la DGII **solo sirve en el FG** — no sirve para sistema propio.
  - Precios de referencia verificados oct-2026: Viafirma RD$2,360 impuestos incluidos por 1 año (renovación igual); Digifirma US$29.95/1 año o US$45/2 años. **Confirma precio y vigencia el día que compras.**
  - Lista oficial: [INDOTEL — Entidades de Certificación](https://indotel.gob.do/firma-digital/entidades-de-certificacion)
  - Viafirma (tributario): [https://viafirma.do/certificado-procesos-tributarios](https://viafirma.do/certificado-procesos-tributarios)
  - Digifirma (Cámara SD): [https://camarasantodomingo.do/digifirma/Certificados-de-Firma-Digital.html](https://camarasantodomingo.do/digifirma/Certificados-de-Firma-Digital.html)
- [ ] Consulta tu **grupo y plazo** en el listado oficial de obligados (ver §7) y tu estatus en [Consulta de RNC](https://dgii.gov.do/herramientas/consultas/Paginas/RNC.aspx).

## 2. Solicitud (etapa 1)

1. OFV → menú **Solicitudes** → “Solicitud para ser Emisor Electrónico” (**FI-GDF-016**).
2. La respuesta llega al **buzón OFV** con URL y credenciales del **Portal de Certificación de FE** (ambientes de pre-certificación y certificación).

> [!tip] Truco
> Revisa el buzón OFV **todos los días** desde que solicitas: los enlaces de activación/credenciales tienen vigencia corta y una solicitud dormida parece “rechazo”. Y ten el certificado digital pedido **en paralelo** a esta etapa: es el lead time externo más largo y no depende de ti.

## 3. Sets de pruebas (etapa 2) — el corazón técnico

El portal corre ~15 pasos en 3 bloques. Postulación: identificas Tipo de Registro (Emisor Electrónico) y Tipo de Software (propio/desarrollado por proveedor), datos del software y URLs de servicios.

**Bloque emitir (pasos 2–6)**
- **Datos e-CF**: envías e-CF de prueba de **cada tipo** que vayas a emitir; la DGII valida estructura (XSD), firma y cálculos.
- **Datos Aprobación Comercial**: envías ACECF de prueba (aceptar/rechazar un e-CF recibido).
- **Simulación e-CF**: emites como en operación real (ambiente simulación).
- **Simulación + Validación de la Representación Impresa (RI)**: tu PDF/impreso debe cumplir formato (datos obligatorios por tipo, “Representación Impresa”, QR y código de seguridad de 6 dígitos derivado del hash de la firma, visible bajo el QR).

**Bloque recibir (pasos 7–11)** — todo emisor es obligatoriamente receptor electrónico:
- Registras **URL de servicios en ambiente de prueba** (webservices públicos HTTPS: recepción de e-CF, recepción de aprobación comercial; autenticación opcional).
- La DGII te **envía e-CF de prueba** → tu sistema debe recibirlos, guardarlos y emitir **Acuse de Recibo firmado** (automático; no implica aceptación).
- La DGII te **envía aprobaciones comerciales de prueba** → tu sistema debe recibirlas y procesarlas.
- En pre-certificación además se exige remitir el **Resumen de Facturas de Consumo Electrónicas (RFCE)** de las E32 menores de DOP250 mil. Conviene implementarlo aunque solo emitas E31.

**Bloque producción (pasos 12–15)**
- Registras **URL de servicios de producción**.
- **Declaración Jurada**: descargas el XML, lo firmas con la **App de Firma Digital** de la DGII y lo subes; declara bajo juramento que las pruebas fueron íntegras.
- **Verificación de estatus**: RNC al día, OFV, Alta NCF. Si todo pasa → **Certificación** y se habilita el menú FE en la OFV.

### Tipos de e-CF (serie E, 13 caracteres: `E` + 2 de tipo + 10 de secuencial)
E31 Crédito Fiscal · E32 Consumo · E33 Nota de Débito · E34 Nota de Crédito · E41 Compras · E43 Gastos Menores · E44 Regímenes Especiales · E45 Gubernamental · E46 Bancaria · E47 Única Factura. Cada tipo tiene su XSD oficial (enlaces en §8).

## 4. Después de certificar: e-NCF y producción

1. En el menú FE de la OFV **solicitas rangos de e-NCF por tipo**. Los rangos vencen el **31 de diciembre del año siguiente** a la autorización: pide lo que vayas a usar, no rangos enormes **(práctica)**.
2. Emisión diaria: generas XML → **firmas** → envías a la DGII al momento de emitir → la DGII responde estado (Aceptado / Aceptado Condicional / Rechazado / En proceso) con **TrackID** para consultar resultado → entregas el e-CF al receptor electrónico, o la **RI** al no electrónico.
3. Secuencia e-NCF **sin reusar jamás**: un e-CF rechazado comercialmente consume su número; se anula con **nota de crédito electrónica (E34)** indicando motivo y se emite un e-CF nuevo.
4. Conserva XML emitidos **y recibidos** + acuses/aprobaciones (art. 13 Ley 32-23; art. 50 Código Tributario).
5. **Contingencia**: si la DGII declara contingencia puedes emitir con serie B temporal bajo el capítulo IX del Decreto 587-24; existe además la modalidad de **envío diferido** (emisión sin conexión; la RI lleva la leyenda correspondiente y la validez se consulta a las 24 h). Implementa el flujo diferido desde el día 1 **(práctica)**.

## 5. Flujo como receptor (también te lo prueban)

- Al recibir un e-CF: **Acuse de Recibo automático firmado** (solo constancia de recepción).
- Conformidad: **Aprobación Comercial (ACECF)** opcional firmada al emisor **y** a la DGII, o aceptar por omisión al reportarlo en el **Formato 606** (a más tardar el día 15 del mes siguiente). Si no envías ACECF: se considera **aceptado** si lo incluyes en el 606 y **rechazado** si lo omites. Tras ACECF no hay cambios.
- Rechazar sin evidencia es perder la discusión después: guarda motivo, responsable y XML en ambos sentidos **(práctica)**.

## 6. Si además quieres venderlo: Proveedor de Servicios de FE (FI-GDF-017)

Requisitos extra sobre ser emisor certificado: actividad económica de desarrollo/venta de software en el RNC, **≥3 contribuyentes certificados con tu sistema**, bitácora de eventos trazable, procedimientos de respaldo/recuperación, página web institucional activa, documento de controles de seguridad (Política de Seguridad), Política de Contingencia, Política de Protección de Datos pública (Ley 172-13) publicada en tu web, canales de soporte con tiempos de respuesta y contacto DGII. Plazo de respuesta: 30 días laborables. Servicios mínimos: emitir/recibir e-CF, acuses, aprobaciones, RFCE y almacenamiento/resguardo.

## 7. Calendario de obligatoriedad (verificar siempre en avisos)

- Ley 32-23 (vigente 16-may-2023): Grandes Nacionales 12 meses · Grandes Locales y Medianos 24 · Pequeños/Micro/No clasificados 36.
- Grandes Locales y Medianos: prórroga al 15-nov-2025; su serie B se dio por vencida el **31-oct-2026** (desde el 1-nov-2026 solo serie E, salvo contingencia).
- Pequeños/Micro/No clasificados: plazo original 15-may-2026 → prórroga automática (Aviso 06-26) al **15-nov-2026**; la DGII informó que anunciará nuevos plazos en el **primer trimestre de 2027** y que de momento no aplicará multas/bloqueos a ese grupo. Confirma el aviso vigente antes de decidir fechas.
- Quien se inscribe en el RNC después de vencido su plazo: **120 días** desde la inscripción.
- Consulta tu grupo y listados oficiales: [Listados de contribuyentes obligados](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Paginas/Listados-contribuyentes-obligados-implementar-facturacion-electronica.aspx)

## 8. Enlaces oficiales (DGII)

- **Índice de documentación e-CF (todo desde aquí):** [Documentación sobre e-CF](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Paginas/documentacionSobreE-CF.aspx)
- Proceso de certificación (sistema propio): [Proceso de Certificación para ser Emisor Electrónico (PDF)](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Documentaciones%20Proceso%20de%20Certificaci%C3%B3n%20FE/Proceso%20de%20Certificacion%20para%20ser%20Emisor%20Electronico.pdf)
- Proceso con proveedor certificado: [PDF](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Documentaciones%20Proceso%20de%20Certificaci%C3%B3n%20FE/Proceso-Certificacion-EmisorElectronico-Proveedor-Servicios-FECertificado.pdf)
- Guía Básica Emisor Electrónico: [PDF](https://dgii.gov.do/publicacionesOficiales/bibliotecaVirtual/contribuyentes/facturacion/Documents/Facturaci%C3%B3n%20Electr%C3%B3nica/Guia-Basica-para-ser-Emisor-Electronico.pdf)
- Guía Básica Proveedor de Servicios FE: [PDF](https://dgii.gov.do/publicacionesOficiales/bibliotecaVirtual/contribuyentes/facturacion/Documents/Facturaci%C3%B3n%20Electr%C3%B3nica/Guia-Basica-Proveedor-de-Servicios-de-Facturacion-Electronica.pdf)
- Informe Técnico e-CF v1.0: [PDF](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Informe%20y%20Descripci%C3%B3n%20T%C3%A9cnica/Informe%20T%C3%A9cnico%20e-CF%20v1.0.pdf)
- Descripción Técnica Servicios DGII: [PDF](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Informe%20y%20Descripci%C3%B3n%20T%C3%A9cnica/Descripcion%20Tecnica%20Servicios%20DGII.pdf)
- Descripción Técnica Servicios Emisores: [PDF](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Informe%20y%20Descripci%C3%B3n%20T%C3%A9cnica/Descripcion%20Tecnica%20Emisores%20Electronicos.pdf)
- Estándares de comportamiento esperado: [PDF](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Informe%20y%20Descripci%C3%B3n%20T%C3%A9cnica/Estandares%20de%20Comportamiento%20Esperado%20en%20la%20Integracion.pdf)
- Representación Impresa (modelos ilustrativos): [PDF](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Informe%20y%20Descripci%C3%B3n%20T%C3%A9cnica/Representaci%C3%B3n%20Impresa%20(Modelos%20ilustrativos).pdf)
- Firmado de e-CF (ejemplo de firma): [PDF](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Instructivos%20sobre%20Facturaci%C3%B3n%20Electr%C3%B3nica/Firmado%20de%20e-CF.pdf)
- Instructivo App Firma Digital: [PDF](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Instructivos%20sobre%20Facturaci%C3%B3n%20Electr%C3%B3nica/Instructivo%20App%20Firma%20Digital.pdf)
- Instructivo de Contingencia: [PDF](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Instructivos%20sobre%20Facturaci%C3%B3n%20Electr%C3%B3nica/Instructivo%20de%20Contingencia%20de%20FE.pdf)
- Instructivo Delegaciones de Roles: [PDF](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Instructivos%20sobre%20Facturaci%C3%B3n%20Electr%C3%B3nica/Instructivo%20Delegaciones%20de%20Roles%20de%20Facturaci%C3%B3n%20Electr%C3%B3nica.pdf)
- Formato e-CF v1.0: [PDF](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Formatos%20XML/Formato%20Comprobante%20Fiscal%20Electr%C3%B3nico%20(e-CF)%20V1.0.pdf) · Acuse de Recibo: [PDF](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Formatos%20XML/Formato%20Acuse%20de%20Recibo%20v%201.0.pdf) · Aprobación Comercial: [PDF](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Formatos%20XML/Formato%20Aprobaci%C3%B3n%20Comercial%20v1.0.pdf) · Anulación e-NCF: [PDF](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Formatos%20XML/Formato%20Anulaci%C3%B3n%20de%20e-NCF%20v1.0.pdf) · RFCE (resumen consumo): [PDF](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Formatos%20XML/Formato%20Resumen%20Factura%20Consumo%20Electr%C3%B3nica%20v1.0.pdf)
- XSD oficiales (31/32/33/34/41/43/44/45/46/47, RFCE, ARECF, ANECF, ACECF, Semilla): carpeta *Documentación Técnica (XSD)* dentro de la [página de documentación](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Paginas/documentacionSobreE-CF.aspx)
- Marco legal: [página](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Paginas/marcoLegal.aspx) · [Ley 32-23 (PDF)](https://dgii.gov.do/legislacion/leyesTributarias/Documents/Otras%20Leyes%20de%20Inter%C3%A9s/32-23.pdf) · [Decreto 587-24 (PDF)](https://dgii.gov.do/legislacion/decretos/Documents/2024/Decreto587-24.pdf)
- Preguntas frecuentes e-CF: [página](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Paginas/preguntasFrecuentes.aspx) · [PDF generales](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Preguntas%20frecuentes/Generales/Preguntas%20Frecuentes%20e-CF%20Generales.pdf)
- Consulta NCF/e-NCF (validar un e-CF con la RI): [https://dgii.gov.do/herramientas/consultas/Paginas/NCF-.aspx](https://dgii.gov.do/herramientas/consultas/Paginas/NCF-.aspx) · [versión app](https://dgii.gov.do/app/WebApps/ConsultasWeb2/ConsultasWeb/consultas/ncf.aspx)
- Proveedores autorizados: [listado](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Paginas/Proveedores-servicios-FE-autorizados.aspx) · Formulario a proveedor (FI-GDF-017) y demás: [Formularios de Solicitudes](https://dgii.gov.do/herramientas/formularios/formularioSolicitudes/Paginas/default.aspx)
- Facturador Gratuito: [página](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Paginas/facturador-gratuito.aspx) · [portal](https://fg.dgii.gov.do/ecf/PortalFG/login) · [Instructivo FG (PDF)](https://dgii.gov.do/cicloContribuyente/facturacion/comprobantesFiscalesElectronicosE-CF/Documentacin%20sobre%20eCF/Instructivos%20sobre%20Facturaci%C3%B3n%20Electr%C3%B3nica/Instructivo-Facturador-Gratuito-de-FE.pdf)
- Comunidad de ayuda: [https://ayuda.dgii.gov.do](https://ayuda.dgii.gov.do) · Contacto FE: `facturacionelectronica@dgii.gov.do` · (809) 689-3444 opción 4.

## 9. Trucos para que salga rápido y bien

1. **El certificado va primero y en paralelo.** Es lo único que depende de un tercero (verificación de identidad). Pídelo como “certificado de persona física para procesos tributarios”, a nombre de quien firmará y con los datos **exactos** que constan en la DGII. Guarda el `.p12` y su clave en un gestor de contraseñas, y prueba firmar un XML de ejemplo con el instructivo *Firmado de e-CF* **antes** de entrar a los sets.
2. **Sanea el estatus antes de cada hito.** RNC al día + Alta NCF + dispositivo OFV funcionando. La solicitud se rechaza/detiene por requisitos formales tontos, no por el software **(práctica: checklist de 10 min en la OFV la semana previa)**.
3. **Itera en pre-certificación, no en certificación.** El portal tiene ambiente de pre-certificación: úsalo para romperte contra el XSD sin quemar intentos del proceso formal. Descarga los XSD y valida cada XML en tu CI antes de enviarlo **(práctica)**.
4. **Certifica el mínimo viable de tipos.** Cada tipo E* que declares suma pruebas. Empieza con los que realmente usas (típico: E31 + E32). Ojo: aun así implementa el RFCE, porque pre-certificación lo pide para E32 < DOP250 mil.
5. **Datos maestros limpios = sets rápidos.** RNC/cédula de compradores **válidos y activos en el padrón** (ya validas dígito verificador en ECF-NODE; súmale la práctica de no emitir a RNC inactivos/suspendidos), catálogo de ITBIS correcto (18/16/0/exento según línea; en E32 el precio **incluye** ITBIS y hay que discriminarlo bien).
6. **Servicios de recepción públicos y rápidos.** La DGII llama tus URLs: dominio propio + TLS público válido (nada de localhost/túneles inestables). Responde el acuse **automático e inmediato** y procesa async detrás (patrón outbox que ya tienes). **Idempotencia por eNCF**: la DGII reenvía; si duplicas, fallas el set **(práctica)**.
7. **Acuse ≠ aceptación.** Acusa todo lo que llegue válido como XML; la decisión comercial es otro paso, con responsable y criterio escrito, cerrando antes del día 15 (606). Rechazo comercial = eNCF quemado + nota de crédito de anulación.
8. **La RI tumba sets enteros.** Usa los *Modelos ilustrativos* oficiales, incluye QR + código de seguridad y los datos obligatorios del tipo. Valídala en simulación antes de pedir la validación formal.
9. **Secuencias con disciplina.** eNCF correlativo por rango autorizado, nunca reusar (ni de rechazados comerciales), llevar control de rango consumido/restante y vencimiento (31-dic del año siguiente). No pidas rangos gigantes al inicio **(práctica)**.
10. **Bitácora completa desde el día 1.** Guarda XML enviado/recibido, TrackID, respuestas DGII, acuses y ACECF con timestamps. Los sets de comunicación lo exigen y fiscalización lo agradece después.
11. **Contingencia implementada, aunque no la uses.** Flujo de envío diferido + procedimiento de contingencia declarada (serie B temporal) probados en simulación; los sets incluyen contingencia.
12. **Declaración jurada al final, no antes.** Solo con los 15 pasos en verde y el estatus reverificado **el mismo día** (al día, Alta NCF, OFV). Prueba la App de Firma Digital con un documento cualquiera antes del día D.
13. **Errores que más tumban sets (auto-check antes de enviar):** orden de elementos ≠ XSD · firma con certificado vencido/de otro titular/no INDOTEL · canonicalización de firma distinta a la demostrativa · eNCF fuera de rango o no correlativo · RNC con guiones/espacios · montos con más de 2 decimales · ITBIS de E32 mal discriminado · fecha/hora de emisión futura · RI sin QR/código de seguridad.
14. **Si venderás el servicio (proveedor):** empieza hoy las políticas (seguridad, contingencia, protección de datos) y la página web institucional; el requisito de “3 contribuyentes certificados” significa que tu primera certificación como emisor es solo el calentamiento.

## 10. Checklist técnico para ECF-NODE (huecos a construir)

- [ ] Generador XML e-CF por tipo (31/32/33/34/41/43/44/45/46/47) validado contra XSD oficial en CI.
- [ ] Firma digital XML-DSig con certificado `.p12` por empresa (custodia cifrada de clave privada, nunca en texto plano en repo).
- [ ] Cliente de envío a DGII + consulta de estado por TrackID (aceptado/condicional/rechazado/en proceso) con reintentos vía outbox.
- [ ] Servicios web públicos de recepción: e-CF entrante (→ acuse firmado), ACECF entrante; endpoints idempotentes por eNCF.
- [ ] Emisor/receptor de Acuse de Recibo y Aprobación Comercial (ACECF/606).
- [ ] RFCE para E32 < DOP250 mil y ANECF para anulación de e-NCF.
- [ ] Secuenciador de rangos e-NCF por tipo con control de vencimiento/consumo.
- [ ] RI de e-CF conforme (QR + código de seguridad) sobre la representación actual.
- [ ] Contingencia + envío diferido con su leyenda en RI.
- [ ] Config por ambiente (pre-certificación/certificación/producción) y almacén de XML (emitidos y recibidos) con bitácora.

> [!warning] Antes de firmar papeles
> Esta nota resume fuentes oficiales consultadas en diciembre de 2026; la DGII mueve plazos por avisos. Confirma grupo/plazo, normas vigentes (01-2020, 06-2018, 587-24) y tu estatus con tu contador antes de la declaración jurada.
