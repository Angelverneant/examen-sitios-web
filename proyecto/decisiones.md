# ⭐ Mi tema (destacado)

- **Nombre del tema:** Twenty Twenty-Five
- **Camino:** Camino 1 (Tema descargado oficial del repositorio de WordPress)
- **Origen y ficha:** https://wordpress.org/themes/twentytwentyfive/
- **Versión:** 1.5
- **Probado hasta (WP y PHP):** WordPress 6.7 / 7.0+ y PHP 7.4 / 8.2 / 8.4
- **Licencia:** Gratuito (GPLv2 o posterior, código abierto de WordPress.org)
- **Soporte de funcionalidades:** Edición completa del sitio (FSE), diseño basado en bloques altamente responsivo, soporte nativo de Lightbox interactivo para imágenes y galerías sin requerir scripts externos, estilos globales con paletas accesibles y total compatibilidad con plugins como Yoast SEO y Forminator.
- **Justificación (por qué lo elegí):**
  Elegí Twenty Twenty-Five por ser el tema oficial de bloques más moderno, liviano y limpio del ecosistema WordPress. Su arquitectura modular permite maquetar el Home respetando fielmente las secciones del prototipo de Stitch (Hero con propuesta de valor clara, beneficios, servicios destacados, galería con ampliación interactiva y llamado a la acción) sin sobrecargar el servidor InfinityFree con constructores visuales pesados como Elementor. Además, ofrece una estructura HTML semántica limpia que garantiza la accesibilidad y contribuye a obtener métricas en verde en Google Lighthouse.
- **Nota de actualización y coherencia:** Tras el checkpoint del 18 de noviembre, se consolidó Twenty Twenty-Five (el tema Twenty más reciente que viene con WordPress) tanto en producción como en el entorno local (LocalWP), garantizando máxima estabilidad técnica y una experiencia fluida en celulares.

---

## Decisión importante: Extra para el 7,0 (8 pts)

- **Mejora seleccionada:** Galería fotográfica interactiva de trabajos realizados con ampliación de imágenes en pantalla completa (Lightbox nativo de WordPress).
- **Por qué es importante para mi emprendimiento:**
  En el negocio de las trenzas africanas (*Trenzadora*), la decisión de compra de las clientas es casi 100% visual. Las interesadas necesitan apreciar con nitidez la prolijidad de las particiones en el cuero cabelludo, la simetría de las Box Braids, la tensión adecuada y el brillo de los accesorios dorados. La funcionalidad de ampliación mediante Lightbox permite inspeccionar cada detalle en alta resolución directamente desde el celular sin salir de la página principal ni recargar el sitio.
- **Sostenibilidad técnica:** Al implementarse con la funcionalidad nativa de WordPress 6.7+ (`"lightbox":{"enabled":true}`) y sobre imágenes redimensionadas y optimizadas en peso (15 KB a 108 KB), no se agregan librerías externas ni código JavaScript pesado, preservando las puntuaciones en verde de Lighthouse.

---

# Decisiones de mi sitio

**Emprendimiento:** Trenzadora – Belleza en Trenzas Africanas  
**Sitio en producción:** https://proyectotrenzadora.infinityfree.io/  
**Sitio en desarrollo local:** http://proyectotrenzadora.local/  
**Fecha:** 4 de noviembre de 2026 · **Última corrección:** 27 de noviembre de 2026 (Examen Final)

---

## 1. Plugins (10 pts)

Se seleccionaron 5 plugins que cubren las necesidades esenciales del emprendimiento: posicionamiento orgánico, captación y contacto con clientas, exposición visual de peinados, integración con redes sociales y seguridad del sitio.

| # | Funcionalidad | Plugin | Gratis o de pago | Qué incluye la versión gratis | Probado hasta (WP) | Requiere PHP | ¿Funciona con tema propio? | Enlace a la ficha |
|---|---|---|---|---|---|---|---|---|
| 1 | SEO (obligatorio) | **Yoast SEO** | Freemium | Análisis SEO y legibilidad en tiempo real, configuración de títulos y metadescripciones, generación automática de mapa del sitio (XML sitemap), integración con Schema.org y vista previa para Google. | 7.1.4 | 7.4 o superior | Sí, se integra mediante las funciones estándar `wp_head()` y `wp_footer()` de cualquier tema. | https://wordpress.org/plugins/wordpress-seo/ |
| 2 | Contacto (obligatorio) | **Forminator** / **Contact Form 7** | Gratuito | Creación y administración de formularios de contacto interactivos, envío de consultas de cotización al correo, validación de campos y soporte de reCAPTCHA para evitar spam. | 7.1.4 | 7.4 o superior | Sí, funciona insertando el bloque nativo o el shortcode del formulario en cualquier página o plantilla. | https://wordpress.org/plugins/forminator/ |
| 3 | Galería de imágenes | **FooGallery** / Galería Bloques con Lightbox | Freemium / Nativo | Galerías adaptables (responsive), visualización en cuadrícula, lightbox integrado para ver peinados en detalle y carga diferida (lazy loading) para optimizar el rendimiento. | 7.1.4 | 7.0 o superior | Sí, se incrusta en cualquier página o tema mediante bloques nativos o shortcode. | https://wordpress.org/plugins/foogallery/ |
| 4 | Redes sociales | **Smash Balloon Social Photo Feed** | Freemium | Visualización del feed de fotos de la cuenta de Instagram de trenzas, diseño adaptable para móviles, personalización de columnas y botón interactivo para seguir la cuenta oficial. | 7.1.3 | 7.4 o superior | Sí, se integra perfectamente mediante bloque oficial de WordPress o mediante el shortcode `[instagram-feed]`. | https://wordpress.org/plugins/instagram-feed/ |
| 5 | Seguridad y firewall | **Wordfence Security** / **Loginizer** | Freemium | Firewall de aplicaciones web (WAF), protección contra ataques por fuerza bruta en el acceso de administración, bloqueo de intentos fallidos y autenticación segura. | 7.1.4 | 7.0 o superior | Sí, opera a nivel de sistema y servidor de WordPress, por lo que es compatible con cualquier tema visual. | https://wordpress.org/plugins/loginizer/ |

---

## 2. Páginas de la fase 1 (5 pts)

Cinco páginas seleccionadas para la primera fase del sitio web. Se respetan las páginas acordadas y publicadas (**Inicio**, **Nosotros** y **Blog**), agregando **Contacto** (obligatoria) y **Servicios** para exhibir el trabajo sin incorporar pasarela de pago ni carro de compras, además de las páginas legales obligatorias (**Política de Privacidad** y **Política de Cookies**).

| # | Página | Por qué la elijo (una línea) |
|---|---|---|
| 1 | **Inicio** (obligatoria) | Portada principal que presenta la propuesta de valor del emprendimiento, prueba de los 5 segundos, galería de estilos y llamados a la acción. |
| 2 | **Contacto** (obligatoria) | Permite que las potenciales clientas resuelvan dudas, coticen estilos específicos y coordinen citas directamente vía formulario o WhatsApp. |
| 3 | **Nosotros** | Comparte la historia, técnica, trayectoria y el compromiso con el cuidado y la salud capilar de las clientas. |
| 4 | **Servicios** | Presenta el catálogo de tipos de trenzas disponibles (Box Braids, trenzas pegadas cornrows, twists senegaleses) con descripciones y recomendaciones. |
| 5 | **Blog** | Espacio informativo con artículos sobre cómo cuidar el cabello trenzado, lavado adecuado y tendencias con 3 entradas temáticas publicadas. |

### Páginas legales complementarias (enlazadas en el pie)
- **Política de Privacidad:** Detalla con transparencia el tratamiento de datos del formulario de contacto y derechos del usuario.
- **Política de Cookies:** Explica el uso exclusivo de cookies técnicas y de seguridad de WordPress sin rastreo publicitario invasivo.

### Páginas que dejo para después
- **Tienda / Carrito de compras / Pasarelas de pago:** se dejan fuera de esta entrega para priorizar la asesoría directa y porque el encargo prohíbe carro y pagos en esta fase.
- **Sistema de reserva y agendamiento automático de citas:** se implementará en una etapa posterior (Etapa 2); en esta fase la coordinación de citas se gestionará a través del formulario de Contacto y enlace directo a WhatsApp.

---

## 3. Plan del tema (5 pts)

- **Nombre del tema:** Twenty Twenty-Five
- **Custom o descargado:** Descargado (tema oficial de bloques de WordPress), porque permite aprovechar la arquitectura modular de bloques nativos (FSE) para reflejar fielmente el prototipo de Stitch, mantener un peso ultraligero sin constructores pesados, y asegurar máxima estabilidad técnica en el hosting gratuito de InfinityFree.
- **Carta Gantt** del desarrollo del sitio:

| Etapa | Desde | Hasta | Notas |
|---|---|---|---|
| Identidad visual | 5 nov | 8 nov | Definición y aplicación de paleta de colores de marca (beige, marrón oscuro, dorado), tipografías legibles y logo. |
| Home | 9 nov | 12 nov | Maquetación y estructura del Home según prototipo de Stitch: Hero claro, beneficios, servicios y llamada a la acción. |
| Páginas y Contenidos | 12 nov | 16 nov | Redacción y diagramación de Nosotros, Servicios y publicación de las 3 entradas del Blog. |
| Plugins | 14 nov | 17 nov | Instalación, configuración y pruebas de Yoast SEO, Forminator y plugins de seguridad. |
| **Checkpoint** | 18 nov | 18 nov | Hito de revisión: verificación del sitio completo, galería, formulario operativo y respuesta móvil. |
| Optimización e Imágenes | 19 nov | 24 nov | Pruebas de velocidad, compresión de imágenes, asignación de atributos ALT y páginas legales. |
| **Entrega y Examen Final** | 25 nov | 27 nov | Hito de cierre: sitio publicado en producción en InfinityFree, réplica en LocalWP, Lighthouse móvil y repositorio entregado. |

### Diagrama visual de la Carta Gantt

```mermaid
gantt
    dateFormat YYYY-MM-DD
    title Plan de desarrollo - Trenzadora
    section Tema y Diseño
    Identidad visual               :2026-11-05, 4d
    Home (Inicio)                  :2026-11-09, 4d
    section Contenido y Plugins
    Páginas (Nosotros, Servicios, Blog) :2026-11-12, 5d
    Plugins (SEO, Contacto, Seguridad)  :2026-11-14, 4d
    Checkpoint                     :milestone, 2026-11-18, 0d
    section Optimización y Examen
    Ajustes, Imágenes y Políticas  :2026-11-19, 6d
    Entrega Examen Final           :milestone, 2026-11-27, 0d
```

---

## 4. Plan B (5 pts)

Estrategia de contingencia ante eventualidades técnicas durante el desarrollo y evaluación:

| Riesgo | Qué hago | Cuándo se activa (fecha o señal) |
|---|---|---|
| El tema Twenty Twenty-Five presenta limitaciones de maquetación en algún dispositivo móvil. | Utilizar Twenty Twenty-Four o Astra como alternativas probadas del repositorio oficial que comparten compatibilidad de bloques. | Si en las pruebas responsivas en celulares se detectan desbordes horizontales o botones inaccesibles. |
| Un plugin genera lentitud o incompatibilidad con la versión de PHP. | Desactivar el plugin y sustituir su funcionalidad mediante bloques nativos del núcleo de WordPress (ejemplo: usar galería nativa de bloques con lightbox en lugar de plugins externos pesados). | Si aparece un error fatal en la pantalla o si el tiempo de carga del sitio excede los 3 segundos. |
| El formulario de contacto no despacha correos debido a restricciones de la función PHP `mail()` en el servidor gratuito. | Mantener de forma permanente y destacada el botón directo de contacto por WhatsApp (`https://wa.me/...`) y la dirección de correo visible (`mailto:`). | Si el mensaje de prueba enviado no llega a la bandeja de entrada tras 10 minutos. |
| Las fotografías de alta resolución de las trenzas reducen la puntuación de rendimiento en Lighthouse. | Utilizar las versiones medianas generadas por WordPress (683x1024 o 300px), activar carga diferida (`loading="lazy"`) y asegurar textos alternativos en todas las imágenes. | Si la auditoría móvil de Lighthouse arroja advertencias críticas de LCP o imágenes sin tamaño definido. |
| El servidor de InfinityFree experimenta errores temporales de disponibilidad (HTTP 500 o 429). | Continuar trabajando y afinando el sitio en el entorno local (LocalWP), conservando copias de seguridad de la base de datos y archivos para sincronizar una vez normalizado el servicio. | Si se presenta un error 500 o 429 persistente por más de 15 minutos en el navegador. |

---

## Cambios respecto de la Sumativa 2 y Checkpoint

| Qué cambié | Qué había antes | Por qué | Evidencia |
|---|---|---|---|
| **Consolidación del tema Twenty Twenty-Five** | Mención a Twenty Twenty-Four o tema custom. | Se ratifica Twenty Twenty-Five en producción y en LocalWP por ser el tema Twenty más reciente y moderno de WordPress, con soporte nativo de Lightbox sin sobrecarga de scripts. | Tema activo en el panel de WordPress y visible en código fuente. |
| **Páginas legales publicadas** | Inexistencia de políticas formalizadas en el sitio. | Se redactaron e implementaron las páginas de Política de Privacidad y Política de Cookies específicas para Trenzadora, enlazadas en el pie de página. | URLs activas en `/politica-de-privacidad/` y `/politica-de-cookies/` y en `parts/footer.html`. |
| **Ampliación interactiva (Extra para el 7,0)** | Galería estática de imágenes. | Se configuró el Lightbox nativo de WordPress en la galería de peinados del Home para que las usuarias puedan apreciar los detalles en pantalla completa. | Galería interactiva con atributo `"lightbox":{"enabled":true}` en el Home. |
| **Asignación completa de textos alternativos (ALT)** | Imágenes de medios sin atributo ALT en la base de datos. | Se actualizaron todos los metadatos `_wp_attachment_image_alt` para garantizar accesibilidad universal y cumplimiento de la rúbrica. | Tabla de metadatos de WordPress actualizada para todos los peinados. |
