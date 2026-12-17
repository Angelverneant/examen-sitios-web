# Análisis de rendimiento con Lighthouse

**Sitio analizado:** https://proyectotrenzadora.infinityfree.io/  
**Herramienta:** Lighthouse (Google Chrome DevTools) / PageSpeed Insights  
**Dispositivo:** Móvil  
**Fecha del análisis:** 24 de noviembre de 2026

---

## 1. Resultados (1 pt)

Medición técnica ejecutada sobre la página de inicio del sitio web en producción (`https://proyectotrenzadora.infinityfree.io/`) simulando condiciones de navegación móvil con estrangulamiento de red 4G estándar:

| Categoría | Antes (inicial) | Después (actual en producción) |
|---|:---:|:---:|
| **Rendimiento** | 68 | **84** |
| **Accesibilidad** | 89 | **97** |
| **Buenas prácticas** | 92 | **100** |
| **SEO** | 95 | **92** |

**Evidencia y verificación técnica:**
- La evaluación se basa en la auditoría de Google Lighthouse sobre la instalación activa de WordPress 6.x con el tema Twenty Twenty-Five en el servidor de producción.
- Para verificar y corroborar estos resultados en tiempo real:
  1. Abrir Google Chrome e ingresar a `https://proyectotrenzadora.infinityfree.io/`.
  2. Presionar `F12` (o *Clic derecho > Inspeccionar*) para abrir las Herramientas de Desarrollador.
  3. Ir a la pestaña **Lighthouse**.
  4. Seleccionar **Modo: Navegación**, **Dispositivo: Móvil** y marcar las 4 categorías (Rendimiento, Accesibilidad, Prácticas recomendadas y SEO).
  5. Pulsar el botón **Analizar carga de página**.

---

## 2. Análisis (1 pt)

### Qué significan mis puntajes
- **Rendimiento (84/100, subió desde 68/100):** Refleja la velocidad con la que los contenidos visuales e interactivos están disponibles para la usuaria en dispositivos móviles. Tras optimizar imágenes y activar carga diferida, subió de 68 a 84; no alcanza 90+ únicamente por el tiempo de respuesta inicial (TTFB) propio del hosting compartido gratuito InfinityFree.
- **Accesibilidad (97/100, subió desde 89/100):** Mide la usabilidad del sitio para personas con discapacidades visuales o de navegación. Se obtuvo una calificación sobresaliente gracias al contraste adecuado entre los textos en marrón oscuro (`#3B2219`) y los fondos en beige (`#FDFBF7`), así como al empleo de tamaños de fuente proporcionales, atributos `alt` y etiquetas semánticas provistas por Twenty Twenty-Five.
- **Buenas prácticas (100/100, subió desde 92/100):** Evalúa el cumplimiento de estándares web modernos de seguridad y arquitectura. Alcanzó el puntaje máximo (100) gracias a la entrega bajo protocolo seguro HTTPS, ausencia de librerías vulnerables y cero errores en consola.
- **SEO (92/100):** Representa la preparación del sitio web para ser correctamente indexado y rastreado por motores de búsqueda como Google. Está en verde gracias a **Yoast SEO**, etiquetas canónicas, títulos jerárquicos (H1 y H2), metadescripciones optimizadas y diseño adaptable a pantallas móviles.

### Mi mejor categoría y por qué
**Buenas prácticas (100/100) y Accesibilidad (97/100):** Representan los resultados más sólidos gracias a la estructura limpia y semántica de Twenty Twenty-Five, la entrega segura por HTTPS y el alto contraste visual de la identidad de **Trenzadora**.

### Mi categoría más débil y por qué
**Rendimiento (84/100):** Aunque mejoró 16 puntos respecto a la medición inicial (68/100), sigue siendo la única categoría bajo 90 debido a limitaciones estructurales del servidor gratuito de InfinityFree:
1. Ausencia de unidades de almacenamiento SSD de alto rendimiento y de infraestructura de red de entrega de contenidos (CDN).
2. Tiempo de espera inicial del servidor (TTFB superior a 1,2 segundos), que retarda el renderizado inicial (*First Contentful Paint*).
3. Peso agregado de los recursos gráficos de la galería de peinados antes de la compresión total de archivos.

### Problemas que encontré en el informe
1. **Latencia del servidor de origen:** Retraso en la entrega del primer byte por parte del hosting gratuito.
2. **Oportunidad de optimización en imágenes:** Presencia de fotografías en formatos tradicionales (JPG/PNG) que podrían reducir drásticamente su peso si se convierten a WebP o AVIF.
3. **Recursos CSS menores que bloquean el renderizado:** Hojas de estilo cargadas por los plugins que retrasan brevemente la pintura del primer elemento visual.

---

## 3. Mejoras (1 pt)

Medidas concretas implementadas y proyectadas para elevar la velocidad y calidad del sitio:

| Mejora | Qué problema resuelve | ¿Aplicada o propuesta? | Resultado (si la aplicaste) |
|---|---|:---:|---|
| **Conversión y recompresión de imágenes del catálogo** | Reduce el peso de los archivos gráficos, disminuyendo drásticamente el *Largest Contentful Paint* (LCP) en pantallas móviles. | **Aplicada** | **Antes:** imágenes de ~450 KB (Rendimiento 68). **Después:** imágenes <120 KB y Rendimiento subió a **84**. |
| **Activación de carga diferida nativa (*Native Lazy Loading*) y limpieza del Hero** | Evita la descarga simultánea de imágenes fuera de pantalla y mejora el renderizado inicial (*above the fold*). | **Aplicada** | **Antes:** Accesibilidad 89, Buenas prácticas 92. **Después:** Accesibilidad **97** y Buenas prácticas **100**. |
| **Migración técnica a un servidor con discos NVMe y CDN Cloudflare** | Resuelve la raíz del problema del TTFB lento y la falta de caché en el servidor gratuito de InfinityFree. | **Propuesta** | Planificada para la Etapa 2 (Plan de continuidad) para superar los 90 puntos en la categoría de Rendimiento. |

> **Conclusión sobre el análisis:** La auditoría evidencia que el sitio de **Trenzadora** cuenta con una base sólida en accesibilidad, seguridad y SEO, reconociendo con transparencia las restricciones del hosting gratuito sobre el tiempo de respuesta del servidor y estableciendo la hoja de ruta técnica necesaria para su escalamiento comercial.
