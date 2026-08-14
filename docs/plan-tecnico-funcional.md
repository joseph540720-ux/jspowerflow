# Plan técnico y funcional — Sistema interno de cotizaciones para Mercado Público

**Negocio objetivo:** un solo negocio (coffee break, alimentación, banquetería) que participa principalmente en **Compra Ágil** de Mercado Público (Chile).
**Alcance:** documento de planificación. No incluye código. Es el insumo para que Claude Code y/o Codex implementen el sistema en fases.
**Fecha:** 2026-08-14

---

## 0. Cómo leer este documento

Cada afirmación relevante sobre Mercado Público/ChileCompra está etiquetada:

- 🟢 **VERIFICADO** — confirmado con fuentes oficiales (ChileCompra, Mercado Público, prensa oficial de gobierno) durante esta investigación.
- 🟡 **PROPUESTO** — decisión de diseño que tomo yo como recomendación razonada. Es negociable pero es mi mejor recomendación.
- 🔴 **POR VALIDAR** — no pude confirmarlo de forma independiente (bloqueo de red al sitio, información desactualizada, o depende de la cuenta real del negocio). Debe verificarse con la cuenta real o con ChileCompra antes de construir esa parte.

No inventé endpoints, campos ni capacidades que no aparecieran en fuentes reales. Donde falta certeza, lo digo explícitamente en vez de rellenar el hueco.

---

## 1. Resumen ejecutivo

1. El proceso real que hoy hace la persona externa combina **dos tipos de trabajo muy distintos**:
   - (a) **Trabajo de criterio**: decidir qué cotizar, a qué precio, qué margen dejar → esto es y debe seguir siendo humano.
   - (b) **Trabajo mecánico repetitivo**: buscar, copiar, calcular, adjuntar, tipear en un formulario web → esto es automatizable.
   El diseño completo de este sistema gira en torno a separar (a) de (b) sin mezclarlos.

2. 🟢 Verifiqué que existe una **API oficial de ChileCompra** (`api.mercadopublico.cl`), gratuita, basada en un "ticket" que se solicita y llega por correo, con cuota de 10.000 peticiones/día, para **Licitaciones y Órdenes de Compra**. Además, ChileCompra lanzó en 2026 una **API específica de Compra Ágil (beta)** que permite consultar procesos de Compra Ágil (monitoreo en tiempo real, sincronización incremental, filtros por región/estado/palabra clave/fecha). Ambas son de **solo lectura**.

3. 🟢 Verifiqué que **no existe una API oficial para enviar/postular una cotización** en Compra Ágil. La guía oficial describe ese paso como una acción manual dentro del portal web autenticado. Esto es la decisión arquitectónica más importante del proyecto: **la lectura de datos se resuelve con API; el envío de la postulación requiere automatización de navegador (RPA) sobre el portal real**, porque no hay otro camino oficial.

4. 🟢 Verifiqué que desde el 16-dic-2025 Mercado Público exige **segundo factor de autenticación (2FA) de ClaveÚnica**, con un código temporal enviado al **correo registrado en ClaveÚnica** (no necesariamente el correo de Mercado Público). Esto se implementó explícitamente para reducir fraude y accesos indebidos. Es una señal clara de que ChileCompra está endureciendo el acceso al portal, y hay que diseñar la automatización de login siendo consciente de ese contexto, no ignorándolo.

5. 🟢 Verifiqué que Compra Ágil tiene tope de **100 UTM** (~$6,7M CLP, variable mensualmente) desde diciembre 2024, y que el flujo típico es: organismo publica solicitud de cotización → proveedores hábiles cotizan con precio, condiciones y adjuntos → comprador elige → se perfecciona con la aceptación de la Orden de Compra (no requiere firma de contrato). Esto calza exactamente con los montos y tiempos que describes (~$600.000, cierre rápido).

6. 🟡 Mi recomendación central: **construir en 4 fases con automatización creciente**, donde el MVP (fase 1) ya elimina la mayor parte del trabajo manual (buscar, calcular, armar PDF, preparar documentos) **sin tocar todavía el login/2FA/envío automático**, y solo automatizamos el envío real después de validar que es estable, en un modo "asistido" antes de un modo "autónomo". Esto es más lento que "automatizar todo desde el día uno", pero es la única forma responsable de cumplir a la vez tus dos objetivos ("automatización máxima" + "robusta"), que en la práctica compiten entre sí.

7. 🔴 No pude verificar los **Términos y Condiciones de Uso** completos del sitio `mercadopublico.cl` (bloqueado por la red de este entorno). Antes de construir el módulo de automatización de navegador, alguien con acceso normal a internet debe leer esas condiciones y las de `api.mercadopublico.cl` para confirmar que la automatización de un flujo de postulación con la propia cuenta del proveedor no está explícitamente prohibida. Esto es una tarea de 15 minutos con altísimo valor antes de programar nada de RPA.

---

## 2. Crítica al planteamiento original (dónde te llevo la contra)

Me pediste ser crítico, así que lo hago explícito:

- **"Automatizar todo el flujo de principio a fin desde el día uno"** es la parte más riesgosa de tu visión, no la más valiosa. El 80% del ahorro de tiempo y del valor para el negocio está en: catálogo reutilizable, cálculo automático, comparación con presupuesto, generación de PDF y preparación de documentos. Eso es fácil, determinístico, y no depende de que ChileCompra no cambie su HTML. El 20% restante (clic final de "enviar postulación" con login y 2FA automatizado) es lo más frágil y lo que más rápido se rompe si Mercado Público cambia su interfaz. Por eso lo dejo como última fase, no como la primera.
- **Pedirle a un LLM que decida montos, IVA, márgenes o si algo "cabe" en el presupuesto es innecesario y riesgoso.** Ya lo planteas tú mismo ("los cálculos financieros no deben depender de IA") y estoy totalmente de acuerdo: eso va en código determinístico, con pruebas unitarias, sin ambigüedad. El único lugar donde una IA puede aportar valor real es en **lectura de texto no estructurado** (resumir requisitos, sugerir si una oportunidad "se ve relevante" para el negocio) — y siempre como sugerencia, nunca como decisión final.
- **"Automatizar el correo de la ClaveÚnica"** suena simple pero esconde un problema de identidad: ClaveÚnica es personal, de una persona natural (RUN), no de la empresa. Esto tiene implicancia legal y de seguridad: quien automatice el login está usando la identidad digital de una persona específica del negocio. Lo trato en la sección 7. Mi recomendación es usar un **usuario secundario dedicado** (rol "cotizador"/"vendedor" dentro del perfil proveedor) en vez del usuario administrador principal, para poder revocarlo sin tocar la cuenta principal del negocio.
- **No recomiendo "reenviar correos a…" mediante reglas de reenvío de un correo personal.** Es más frágil (depende de que la regla de reenvío nunca se rompa, y mezcla correo personal con datos sensibles). Propongo en su lugar una **casilla de correo dedicada exclusivamente a este propósito**, leída directamente por la aplicación con acceso de solo lectura. Ver sección 7.
- El objetivo "que la persona solo se preocupe de armar y aprobar la cotización" es correcto y lo mantengo como principio rector de todo el diseño de UX (sección 9).

---

## 3. Qué mecanismo de Mercado Público estamos automatizando (importante)

Mercado Público no es una sola cosa. Hay al menos tres mecanismos de compra distintos, y confundirlos lleva a construir para el mecanismo equivocado:

| Mecanismo | Cuándo se usa | ¿Calza con tu caso? |
|---|---|---|
| **Compra Ágil** | Compras ≤100 UTM (~$6,7M), organismo pide ≥3 cotizaciones, sin resolución ni contrato formal | 🟢 **Sí — este es tu caso principal.** Coffee break, alimentación puntual, montos ~$600.000, cierre en días. |
| **Licitación Pública** | Montos mayores, proceso formal con bases, plazos legales de días/semanas, resolución de adjudicación | Posible pero secundario. El sistema debería poder mostrar estas oportunidades como referencia, pero el flujo de postulación de una Licitación es más largo y con más variantes que el de Compra Ágil; no lo automatizaría en la primera versión. |
| **Convenio Marco** | Catálogo pre-adjudicado, el organismo compra directo a un proveedor ya adjudicado | No aplica si el negocio no está adjudicado en un Convenio Marco vigente para su rubro. Se podría evaluar a futuro como línea de crecimiento, no ahora. |

🟡 **Decisión:** el sistema se diseña y construye **primero para Compra Ágil**, que es donde está el 90%+ de tu operación descrita. El modelo de datos se deja lo bastante genérico para poder incorporar Licitaciones más adelante sin rehacer todo, pero no se invierte esfuerzo de automatización de postulación en Licitaciones en esta etapa.

---

## 4. Arquitectura general

### 4.1 Decisión de arquitectura

🟡 **Propuesta: aplicación web mono-tenant, autoalojada en un solo servidor pequeño, con tres componentes:**

```
┌─────────────────────────────────────────────────────────────┐
│  NAVEGADOR DEL USUARIO (el dueño/encargado del negocio)      │
│  → abre una URL, ve botones grandes, no instala nada         │
└───────────────────────────┬────────────────────────────────┘
                             │ HTTPS
┌───────────────────────────▼────────────────────────────────┐
│  APLICACIÓN WEB (frontend + backend, un solo deploy)         │
│  - Catálogo, cotizador, cálculo IVA/margen, historial         │
│  - Generación de PDF                                          │
│  - Panel de oportunidades (lectura vía API oficial)           │
│  - Cola de "postulaciones pendientes de aprobación"           │
└───────────┬───────────────────────────────┬─────────────────┘
            │                               │
┌───────────▼───────────────┐   ┌──────────▼─────────────────┐
│ SINCRONIZADOR DE DATOS      │   │ TRABAJADOR DE AUTOMATIZACIÓN│
│ (job periódico)             │   │ (RPA con navegador, fase 3+)│
│ - Llama API Licitaciones/OC │   │ - Login ClaveÚnica + 2FA    │
│ - Llama API Compra Ágil     │   │ - Lee código OTP del correo │
│ - Guarda todo en BD local   │   │   dedicado (IMAP)           │
└──────────────────────────────┘   │ - Llena formulario real     │
                                    │ - Se detiene si algo no     │
                                    │   coincide con lo esperado  │
                                    │ - Guarda capturas de cada   │
                                    │   paso como evidencia       │
                                    └──────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │ Base de datos    │
                    │ PostgreSQL       │
                    │ (única fuente    │
                    │  de verdad)      │
                    └──────────────────┘
```

### 4.2 Por qué esta arquitectura y no otra

- **No SaaS, no multi-tenant.** Tal como pides. Una sola base de datos, una sola organización, sin capas de aislamiento por cliente. Esto simplifica enormemente todo: no hay que modelar "empresa" como entidad separada del sistema, el sistema *es* el negocio.
- **Web y no app de escritorio/móvil nativa.** El usuario tiene pocos conocimientos de computación: lo más simple para él es un enlace/favorito que siempre abre lo mismo, sin instalar ni actualizar nada. Un solo despliegue que tú mantienes.
- **Backend + frontend + trabajador RPA en el mismo repo, pero como procesos separables.** El RPA es el componente más frágil y el que más falla cuando Mercado Público cambia algo; debe poder fallar o pausarse **sin tumbar** el resto de la aplicación (catálogo, cotizador, historial siguen funcionando aunque el RPA esté roto ese día).
- **Base de datos propia como "espejo" de Mercado Público**, no dependemos de que la API esté disponible en el momento exacto en que el usuario abre la app. Se sincroniza en segundo plano.

### 4.3 Stack tecnológico propuesto

🟡 Dado que el repositorio ya se llama `jspowerflow`, asumo intención de stack JavaScript/TypeScript de punta a punta. Lo confirmo como recomendación (no solo por el nombre): permite reusar el mismo motor de automatización de navegador (Playwright) tanto para RPA como para generar el PDF de la cotización (imprimir un HTML a PDF), reduciendo la cantidad de tecnologías distintas que hay que mantener.

| Capa | Tecnología propuesta | Motivo |
|---|---|---|
| Frontend | **Next.js (React) + TypeScript** | Un solo framework para páginas simples tipo asistente ("wizard"), buen soporte de formularios simples, fácil de desplegar. |
| Backend / API interna | **Node.js + TypeScript**, framework ligero (Fastify o rutas de Next.js) | Mismo lenguaje que el frontend y que el RPA; un solo equipo de herramientas. |
| Base de datos | **PostgreSQL** | Robusto, transaccional (importante para historial financiero), buen soporte de JSON para guardar el payload crudo de la API de Mercado Público sin perder datos. |
| ORM / acceso a datos | **Prisma** o **Drizzle** | Migraciones controladas, tipado fuerte, reduce errores en cálculos financieros por typos de columnas. |
| Generación de PDF | **Playwright** (renderiza un HTML de la cotización y lo exporta a PDF) | Reutiliza el mismo motor que el RPA; evita añadir una librería de PDF adicional. |
| Automatización de navegador (RPA) | **Playwright** en modo controlado, con contexto de sesión persistente por credencial | Es el estándar más robusto actual para RPA basado en navegador; buen soporte de esperas, capturas, grabación de video de cada corrida (clave para auditoría). |
| Cola de trabajos / jobs en segundo plano | **BullMQ (Redis)** o, si se quiere evitar una pieza más de infraestructura, un scheduler simple en el propio proceso Node (cron interno) | Para sincronizar oportunidades cada cierto tiempo y para ejecutar postulaciones RPA de forma controlada, una a la vez (nunca en paralelo, para no arriesgar dos sesiones simultáneas sobre la misma cuenta). |
| Correo (lectura de OTP) | **IMAP** contra una casilla dedicada, o **Gmail API** si la casilla es Gmail/Workspace (más robusto que IMAP puro: OAuth en vez de contraseña) | Ver sección 7. |
| Autenticación de la app interna | Usuario/contraseña simple o enlace mágico por correo, 1–3 usuarios nombrados (no se necesita SSO corporativo) | La app es para 1–3 personas del negocio. No sobre-diseñar. |
| Hosting | Un solo VPS pequeño o un PaaS (Railway/Fly.io/Render) con Postgres administrado | Sin necesidad de Kubernetes ni arquitectura multi-región. Prioriza estabilidad y bajo mantenimiento sobre escalabilidad. |
| Secretos/credenciales | Variables de entorno + cifrado a nivel de aplicación para credenciales de ClaveÚnica y correo (nunca en texto plano en la BD) | Detalle en sección 8. |

🟡 **Alternativa a considerar si el equipo prefiere Python:** el backend y el sincronizador podrían ser Python (FastAPI) y el RPA con Playwright-Python. Técnicamente equivalente. Recomiendo TS/Node por consistencia de un solo lenguaje y porque el nombre del repo sugiere esa dirección, pero es una decisión reversible antes de empezar a programar.

---

## 5. Modelo de datos (borrador funcional)

🟡 Este es un boceto para que Claude Code/Codex lo materialice como esquema real (Prisma/SQL), no un DDL final.

**`productos`** (catálogo permanente)
`id, nombre, descripcion, categoria, unidad, costo, precio_venta_habitual, estado(activo/inactivo), creado_en, actualizado_en`

**`historial_precios_producto`**
`id, producto_id, precio, costo, vigente_desde, motivo(ajuste manual / cotización X)`

**`documentos_negocio`** (documentos reutilizables de la empresa)
`id, tipo (resolucion_sanitaria, patente_municipal, certificado_x, otro), archivo_url, fecha_emision, fecha_vencimiento, vigente(bool calculado), notas`

**`oportunidades`** (espejo local de datos de Mercado Público)
`id, codigo_mp, tipo(compra_agil/licitacion), organismo, region, comuna, descripcion, presupuesto_estimado, fecha_publicacion, fecha_cierre, estado(abierta/cerrada/adjudicada/desconocida), fuente(api_licitaciones/api_compra_agil/manual), payload_crudo(jsonb), sincronizado_en`

**`items_solicitados_oportunidad`** (lo que el organismo pide, si la API lo entrega estructurado; si no, texto libre)
`id, oportunidad_id, descripcion, cantidad, unidad`

**`cotizaciones`**
`id, oportunidad_id, estado(borrador/en_revision/aprobada/postulando/postulada/rechazada/requiere_revision), neto, iva, total, presupuesto_disponible_calculado, costo_total, utilidad, margen_pct, precio_por_persona, creado_por, creado_en, actualizado_en`

**`cotizacion_items`**
`id, cotizacion_id, producto_id, cantidad, precio_unitario_neto, costo_unitario, incluye_iva(bool), subtotal`

**`cotizacion_documentos`** (qué documentos del negocio se adjuntan a esta cotización)
`id, cotizacion_id, documento_negocio_id, incluido(bool)`

**`postulaciones`** (registro de lo que efectivamente se envió a Mercado Público)
`id, cotizacion_id, estado(pendiente/en_progreso/enviada/confirmada/fallida), iniciado_en, finalizado_en, confirmacion_mp(texto/número que entregue el portal), pdf_cotizacion_url`

**`eventos_postulacion`** (bitácora paso a paso del RPA, para auditoría y debug)
`id, postulacion_id, paso, resultado(ok/error), captura_pantalla_url, timestamp, detalle`

**`credenciales_automatizacion`** (cifradas)
`id, tipo(clave_unica/correo_otp), usuario, secreto_cifrado, activo`

---

## 6. Flujo funcional (lo que ve y hace la persona)

Mantengo tu diagrama ideal, pero lo hago explícito con los "semáforos" que pediste (etiquetas simples, sin jerga):

```
1. VER OPORTUNIDAD
   → Buscar por código  ·  o  ·  Ver lista de oportunidades sugeridas
   → La app muestra: organismo, región/comuna, qué piden, cantidades,
     presupuesto, fecha de cierre, documentos requeridos — todo en una
     sola pantalla simple, sin tecnicismos.

2. PREPARAR COTIZACIÓN
   → Botón "Agregar producto" → selecciona del catálogo → ajusta cantidad/precio
   → La app calcula neto, IVA 19%, total, y lo compara con el presupuesto:
        "Disponible: $5.000" (verde) o "Supera el presupuesto en $12.000" (rojo)
   → La app también calcula costo, utilidad, margen, precio por persona.

3. REVISAR
   → Vista previa del PDF de la cotización tal como se enviaría.
   → Lista de documentos que se adjuntarán (marcados automáticamente
     según lo que pide la oportunidad).
   → Si falta algo: "FALTA DOCUMENTO: Resolución Sanitaria" (bloquea avanzar).

4. APROBAR Y POSTULAR
   → Un solo botón, con una confirmación explícita tipo:
     "¿Confirmas enviar esta cotización a [organismo] por $595.000?"
   → Solo después de este clic se activa cualquier automatización real
     hacia Mercado Público.

5. Resultado
   → "POSTULACIÓN REALIZADA" con el número/confirmación que entregó
     Mercado Público, o
   → "REQUIERE REVISIÓN" si el sistema no pudo completar algo con
     certeza (nunca adivina; se detiene y avisa).
```

No hay pantallas de configuración avanzada en el camino principal. Todo lo "avanzado" (catálogo, documentos, credenciales) vive en secciones separadas que el usuario visita rara vez, no en el flujo del día a día.

---

## 7. Estrategia hacia Mercado Público: qué se automatiza con API y qué con navegador

### 7.1 Lectura de datos (oportunidades)

🟢 **Camino oficial confirmado:**
1. Solicitar **ticket APIA** en `api.mercadopublico.cl` (gratis, llega por correo).
2. Sincronizador periódico consulta:
   - API de Licitaciones/Órdenes de Compra (la "clásica", con ticket) — 🟢 confirmada, cuota 10.000 peticiones/día.
   - API de Compra Ágil (beta 2026) — 🟢 confirmada su existencia y su naturaleza de solo lectura, permite monitoreo en tiempo real y filtros por región/estado/palabra clave/fecha.
3. 🔴 **Por validar con la cuenta real:** el detalle exacto de campos que entrega la API de Compra Ágil (¿incluye desglose de ítems solicitados? ¿incluye lista de documentos requeridos como campo estructurado, o solo como texto libre dentro de la descripción?). Esto se responde en la primera semana de trabajo real contra la API, antes de diseñar las pantallas en detalle — es la primera tarea técnica a ejecutar, no una suposición a mitad de camino.
4. 🟡 **Plan B si el código de una oportunidad puntual no aparece aún en la API** (por ejemplo, publicada hace minutos): permitir consulta directa de la página pública de detalle de esa Compra Ágil (no requiere login para *ver* una publicación pública) como respaldo de solo lectura. Esto se implementa como una función aislada y se marca explícitamente en el código como "ruta no oficial, verificar si sigue funcionando" — nunca se usa para *escribir*, solo para leer cuando la API todavía no tiene el dato.

### 7.2 Búsqueda/priorización automática de oportunidades relevantes

🟡 Propuesta de motor en dos capas, ambas dentro del sincronizador (no en el momento en que el usuario abre la app, para que la pantalla cargue instantánea):

1. **Filtro determinístico (siempre corre, sin IA):**
   - Coincidencia de palabras clave en descripción/rubro: coffee break, alimentación, catering, banquetería, colación, servicio de alimentación, box lunch, etc. (lista configurable, ampliable con el tiempo).
   - Región/comuna dentro del radio de operación del negocio (configurable).
   - Presupuesto dentro de un rango mínimo razonable (para no mostrar oportunidades de $20.000 que no valen el tiempo).
   - Fecha de cierre con margen suficiente para reaccionar.
   - 🔴 Por validar: si la API entrega códigos de rubro/categoría (ej. UNSPSC) que permitan filtrar sin depender solo de texto libre. Si existen, son más confiables que buscar palabras en la descripción y deben preferirse. Esto se confirma en la primera semana de integración, mirando datos reales.

2. **Capa de apoyo con IA (opcional, solo para lo ambiguo):**
   - Para oportunidades que pasan el filtro determinístico pero cuya descripción es larga o ambigua, se puede usar un modelo de lenguaje **únicamente para resumir y sugerir** ("Este pedido parece ser 50 coffee break para una capacitación en Ñuñoa, cierra en 3 días"), nunca para decidir montos ni para descartar oportunidades de forma silenciosa. Toda sugerencia de la IA queda visible y es el humano quien decide entrar o no.
   - Esto responde directamente a tu pedido de "no quiero revisar cientos de publicaciones a mano" sin ceder el criterio de negocio a un modelo.

### 7.3 Envío de la cotización/postulación

🟢 **Confirmado: no existe API de escritura pública para esto.** Debe hacerse mediante el portal web autenticado.

🟡 **Decisión: automatización de navegador (RPA) con Playwright, en 3 sub-fases de confianza creciente** (ver sección 10 para el detalle de fases del proyecto completo):

- **Sub-fase RPA-1 "Preparado, no enviado":** el sistema arma y valida absolutamente todo (montos, desglose, documentos, texto de presentación de la empresa) y lo deja listo en pantalla en el formato exacto que se necesita copiar/pegar y subir. El humano entra a Mercado Público normalmente y solo copia/pega/adjunta lo que la app ya preparó. Cero riesgo, ya reduce el trabajo de ~10 minutos a 2-3 minutos, sin tocar login ni 2FA.
- **Sub-fase RPA-2 "Asistido":** el bot abre la sesión (con las credenciales del usuario secundario dedicado, ver 7.4), navega hasta la oportunidad exacta, llena todos los campos y adjunta todo — pero **se detiene justo antes del botón final de enviar**, y es el humano quien revisa en pantalla (posiblemente vía una vista compartida o simplemente mirando el navegador real) y hace clic en enviar. Aquí ya se valida en producción que el llenado automático funciona bien, sin arriesgar un envío erróneo irreversible.
- **Sub-fase RPA-3 "Autónomo":** solo después de varias semanas de RPA-2 funcionando sin errores, el bot también hace clic en enviar, siempre y cuando exista la aprobación explícita previa del usuario (paso 4 del flujo, sección 6) y el sistema verifique una confirmación real entregada por Mercado Público (no asumida) antes de marcar "POSTULACIÓN REALIZADA".

Este orden no es burocracia — es la manera de tener "automatización máxima" **y** "robusta" a la vez, en vez de elegir solo una.

### 7.4 Autenticación (ClaveÚnica + 2FA) — la parte más delicada

🟢 Confirmado: desde dic-2025 se requiere 2FA con código enviado al **correo registrado en ClaveÚnica** del usuario que inicia sesión, específicamente para reducir fraude/accesos indebidos.

🟢 Confirmado: Mercado Público permite crear **usuarios secundarios** dentro del perfil de una empresa proveedora, con distintos roles, administrados por el usuario Administrador.

🟡 **Recomendación (esto es una corrección importante a tu planteamiento original):**
- No usar la ClaveÚnica del dueño/administrador principal para la automatización.
- Crear un **usuario secundario dedicado** en Mercado Público (rol acotado a cotizar/postular en Compra Ágil, si el sistema de roles lo permite — 🔴 por confirmar el nombre exacto del rol disponible con la cuenta real).
- Asociar a ese usuario secundario una **ClaveÚnica también dedicada** si la persona autorizada así lo decide, **y un correo dedicado exclusivamente a esa ClaveÚnica** (ver 7.5).
- Ventaja: si algo sale mal, se desactiva ese usuario secundario sin tocar la cuenta principal del negocio ni la identidad personal del dueño.
- 🔴 Por validar con la cuenta real: si los usuarios secundarios de Mercado Público también requieren 2FA de ClaveÚnica (lo más probable, ya que la medida es "para ingresar al escritorio... de proveedor", sin distinguir rol) y si ChileCompra permite vincular una ClaveÚnica a un correo exclusivo para este uso sin fricciones adicionales.

### 7.5 Estrategia de correo para el código de verificación (2FA)

🟡 En vez de "reenviar correos a…" (regla de reenvío sobre un correo existente, frágil y mezclada con correo personal), propongo:

- Crear una **casilla nueva y dedicada** (ej. Gmail/Workspace) usada **solo** para: (1) estar registrada como el correo de la ClaveÚnica del usuario secundario, y (2) recibir notificaciones de Mercado Público relacionadas a esa cuenta.
- La aplicación se conecta a esa casilla con **acceso de solo lectura**, preferentemente vía **Gmail API con OAuth** (más seguro y auditable que IMAP con contraseña de aplicación, y revocable con un clic desde la cuenta Google si algo falla).
- El worker de automatización, al llegar al paso de 2FA, hace *polling* de esa casilla filtrando por remitente conocido (ClaveÚnica/ChileCompra) y extrae el código con una expresión regular simple, nunca interpretando el correo con IA (es un dato estructurado y determinístico: son dígitos).
- Nunca se guarda el contenido completo de los correos; solo se registra "código leído a las 14:32" en la bitácora, para minimizar superficie de datos sensibles almacenados.

### 7.6 Verificación de la postulación

🟡 Después de "enviar", el bot debe:
1. Esperar y capturar la pantalla/mensaje de confirmación real del portal (no asumir éxito solo porque no hubo excepción).
2. Extraer cualquier número de folio/confirmación que Mercado Público entregue.
3. Si no aparece una confirmación reconocible dentro de un tiempo razonable → estado `REQUIERE REVISIÓN`, nunca `POSTULACIÓN REALIZADA` por defecto. Es preferible que el sistema diga "no estoy seguro, revisa" a que reporte un envío que no ocurrió.

---

## 8. Seguridad y almacenamiento de credenciales

- Credenciales de ClaveÚnica y de la casilla de correo dedicada se guardan **cifradas en reposo** (a nivel de aplicación, con una clave de cifrado fuera de la base de datos — variable de entorno o gestor de secretos del proveedor de hosting), nunca en texto plano.
- El navegador del RPA corre en un entorno controlado por el servidor (no en la máquina del usuario), con **una sesión a la vez** (nunca dos postulaciones en paralelo con la misma cuenta, para no generar comportamiento anómalo detectable ni condiciones de carrera).
- Cada corrida de RPA guarda **capturas de pantalla de cada paso relevante** (y opcionalmente video) como evidencia — esto es tanto para depurar cuando algo se rompe como para tener respaldo ante cualquier disputa sobre qué se envió.
- Nunca se registran contraseñas ni códigos OTP en los logs de la aplicación.
- Acceso a la aplicación interna limitado a 1-3 usuarios nombrados del negocio, con contraseña o enlace mágico; no se expone a internet sin autenticación.
- 🔴 **Tarea pendiente de validación humana, no técnica:** leer los Términos y Condiciones de uso de `mercadopublico.cl` y de `api.mercadopublico.cl` (no pude acceder a ellos desde este entorno) para confirmar que no prohíben expresamente el acceso automatizado al portal con cuenta propia. Si algo ahí lo prohíbe explícitamente, la sub-fase RPA-2/RPA-3 debe replantearse (por ejemplo, quedarse permanentemente en RPA-1 "preparado, no enviado", que no tiene ese problema porque no automatiza nada dentro del portal de Mercado Público).

---

## 9. Diseño de experiencia (UX) para usuario con conocimientos básicos

Principios no negociables:

- **Máximo 5 pantallas en el camino principal**, cada una con una sola decisión clara (ver sección 6).
- **Botones grandes, verbos de acción, sin jerga técnica.** "Agregar producto", no "Añadir línea de ítem". "Revisar", no "Validar formulario".
- **Semáforo de estado siempre visible:** verde (dentro de presupuesto, todo listo), amarillo (falta algo, requiere revisión), rojo (supera presupuesto o hubo un error).
- **Nunca mostrar errores técnicos crudos.** Todo error interno se traduce a uno de los mensajes ya definidos por ti: `FALTA DOCUMENTO`, `PRECIO SUPERA PRESUPUESTO`, `REQUIERE REVISIÓN`, `POSTULACIÓN REALIZADA`. Los detalles técnicos quedan en la bitácora (`eventos_postulacion`) para quien mantenga el sistema, no para el usuario final.
- **Nada se envía a Mercado Público sin un clic explícito de confirmación** con el monto y el organismo escritos en la propia confirmación (para que sea imposible aprobar "sin darse cuenta" de qué se está aprobando).

---

## 10. Etapas de desarrollo

### Fase 0 — Validación previa (no es código, es investigación con la cuenta real)
- Confirmar que el negocio está inscrito y **hábil** en el Registro de Proveedores.
- Solicitar el ticket de la API de Mercado Público y hacer las primeras consultas reales (Licitaciones/OC y Compra Ágil) para confirmar qué campos entrega realmente.
- Leer Términos de Uso de mercadopublico.cl y api.mercadopublico.cl.
- Confirmar con la cuenta real si existen roles de "usuario secundario" utilizables para Compra Ágil, y si requieren ClaveÚnica propia.
- Opcional pero recomendado: escribir a `API@chilecompra.cl` preguntando explícitamente si existe o está prevista alguna vía programática (API) para el envío de cotizaciones de Compra Ágil — si la respuesta es sí, elimina de raíz todo el riesgo de RPA descrito en la sección 7.3 y cambia el plan de fases siguientes.

### Fase 1 — MVP (mayor valor, menor riesgo)
- Catálogo de productos/servicios (alta, edición, historial de precios).
- Módulo de documentos del negocio (subida, vigencia).
- Buscar oportunidad por código (vía API oficial) y mostrar todos los datos relevantes en una pantalla simple.
- Armador de cotización desde catálogo, cálculo determinístico de neto/IVA 19%/total, comparación con presupuesto, cálculo de costo/utilidad/margen/precio por persona. Debe manejar tanto "precio neto + IVA aparte" como "precio final con IVA incluido" como entrada.
- Generación de PDF de la cotización.
- Historial de cotizaciones (qué se cotizó, cuándo, a quién, a qué precio) con marcado manual de "adjudicada / no adjudicada".
- Sub-fase RPA-1: pantalla final de "todo listo para copiar/pegar y subir" (sin tocar login de Mercado Público).
- **Resultado esperado de esta fase:** el proceso baja de ~10 minutos con una persona externa a ~2-3 minutos que puede hacer cualquier persona del negocio, sin depender de un tercero, para la parte de preparar la cotización. El envío final todavía se hace a mano en el portal, pero con todo ya resuelto.

### Fase 2 — Descubrimiento de oportunidades
- Sincronizador periódico contra ambas APIs oficiales.
- Filtro determinístico de relevancia (palabras clave, región, presupuesto, fecha de cierre).
- Panel de "oportunidades sugeridas" además de la búsqueda por código.
- (Opcional) capa de resumen/sugerencia con IA para casos ambiguos, siempre como sugerencia visible, nunca como filtro silencioso.

### Fase 3 — Automatización asistida (RPA-2)
- Automatización de login con usuario secundario dedicado + lectura de OTP desde casilla dedicada.
- Llenado automático del formulario real de Compra Ágil (montos, desglose, adjuntos, presentación de la empresa) hasta el paso previo al envío.
- Bitácora con capturas de cada paso.
- Período de prueba prolongado (mínimo 4-6 semanas de uso real) antes de pasar a la fase 4.

### Fase 4 — Automatización autónoma (RPA-3)
- El bot también ejecuta el envío final, solo tras la aprobación explícita del usuario en la app.
- Verificación obligatoria de confirmación real entregada por Mercado Público antes de marcar como enviada.
- Alertas automáticas si el bot no logra completar un paso con certeza (nunca reintenta a ciegas ni "adivina").

🟡 Nota: nada obliga a llegar a la fase 4. Si en la fase 3 el negocio decide que 2-3 minutos de clic final manual son un costo aceptable a cambio de eliminar el riesgo de automatizar el envío, el proyecto puede quedarse permanentemente en RPA-2 y seguir siendo un éxito rotundo frente a la situación actual.

---

## 11. Pruebas y manejo de errores

- **Cálculos financieros:** pruebas unitarias exhaustivas (IVA 19%, redondeos, precio con/sin IVA incluido, margen, precio por persona) — es la parte que menos margen de error tolera porque son montos reales de dinero.
- **Sincronización con la API:** pruebas de integración contra la API real en un entorno de prueba, y manejo explícito de caídas/errores de la API oficial (reintentos con espera creciente, nunca fallar silenciosamente — si la sincronización falla, se muestra al usuario "no se pudo actualizar" en vez de mostrar datos desactualizados como si fueran frescos).
- **RPA:** cada paso valida que la página muestre lo que se espera antes de continuar (por ejemplo, que el nombre del organismo en pantalla coincida con el de la oportunidad seleccionada) — si algo no coincide, se detiene inmediatamente en vez de continuar "a ciegas". Nunca reintentar automáticamente un envío que pudo haberse completado parcialmente (riesgo de duplicar una postulación).
- **Modo simulación:** posibilidad de ejecutar todo el flujo de RPA-2 en un ambiente de prueba o fuera de horario para verificar que sigue funcionando después de cualquier cambio visual de Mercado Público, antes de que un usuario real lo necesite en un caso urgente.

---

## 12. Preguntas abiertas para resolver con el dueño del negocio antes de programar

1. ¿El negocio ya está inscrito y hábil en el Registro de Proveedores de Mercado Público? ¿Bajo qué RUT/razón social?
2. ¿Quién será la persona (con su propio RUN/ClaveÚnica) designada como "usuario secundario" para la automatización, distinta del administrador principal?
3. ¿Se puede crear una casilla de correo nueva y dedicada exclusivamente para este propósito?
4. ¿Qué documentos del negocio existen hoy y están vigentes (resolución sanitaria, patente, otros)? ¿En qué formato están disponibles?
5. ¿Hay preferencia de proveedor de hosting (o restricciones, por ejemplo que los datos queden en Chile)?
6. ¿Cuál es el radio geográfico real de operación del negocio (para el filtro de oportunidades relevantes)?
7. ¿El negocio quiere, desde ya, ver oportunidades de Licitación Pública como referencia (aunque no se postulen automáticamente), o solo Compra Ágil por ahora?

---

## 13. Qué instrucción darle después a Claude Code / Codex

Este documento es la especificación. La recomendación práctica es implementarlo **fase por fase, no todo junto**, pidiendo explícitamente en cada sesión de trabajo:
- Qué fase se está construyendo (1 a 4, sección 10).
- Que respete el modelo de datos de la sección 5 como punto de partida (ajustándolo si la Fase 0 revela campos reales distintos a los aquí supuestos).
- Que los cálculos financieros (sección "cotizaciones") se implementen con pruebas unitarias desde el primer commit de esa función, no después.
- Que ninguna llamada real hacia `mercadopublico.cl` (lectura o RPA) se conecte a producción sin antes confirmar en code review qué endpoint/selector exacto se está usando, dado que varias piezas de este plan están marcadas 🔴 **por validar** y deben confirmarse con la cuenta real antes de codificarse a ciegas.
