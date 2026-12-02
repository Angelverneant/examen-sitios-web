# 02 - Prompts para la Optimización de Imágenes y Accesibilidad

Este documento recoge las instrucciones y correcciones efectuadas para la optimización de las imágenes del sitio web, asegurando tamaños adecuados, textos alternativos (ALT) descriptivos y un rendimiento móvil sobresaliente.

---

## Prompt 1: Estrategia de optimización de imágenes y formatos para la web

```markdown
Revisa la biblioteca de medios de mi sitio WordPress Trenzadora. Las fotografías originales de clientas y peinados pesan entre 300 KB y 3 MB.
Dime cómo optimizarlas para que:
1. No superen los 100-150 KB en su versión web para no ralentizar el hosting InfinityFree.
2. Se muestren nítidas en pantallas retina de celulares sin deformarse ni pixelarse.
3. Se aproveche el sistema de miniaturas y tamaños responsivos de WordPress.
```

## Qué respondió

La IA sugirió instalar un plugin automatizado de compresión en la nube como Smush o Imagify con cuenta de API.

## Qué corregí o rechacé, y por qué

- **Rechacé el uso de plugins de compresión con API en la nube:** Muchos de estos plugins requieren registro, consumen cuotas gratuitas rápidamente o fallan en hostings gratuitos debido a límites de tiempo de ejecución (timeout) o restricciones de cURL.
- **Solución implementada:** Se aprovecharon las versiones intermedias generadas por el propio núcleo de WordPress (resoluciones medianas de 683x1024, 768px y 300px), que reducen automáticamente el peso a rangos entre 15 KB y 108 KB por imagen. Además, en los bloques del Home se configuró la carga diferida nativa (`loading="lazy"`) y atributos `srcset` para que cada dispositivo descargue únicamente el tamaño que necesita.

---

## Prompt 2: Creación de Textos Alternativos (ALT) útiles y accesibles

```markdown
Ayúdame a redactar los textos alternativos (atributo ALT) para cada una de las imágenes que se muestran en el sitio de Trenzadora (logo, fotos del hero, servicios, galería y blog).

Requisitos:
- Deben ser descriptivos para lectores de pantalla utilizados por personas con discapacidad visual.
- Deben indicar el estilo específico de peinado (Box Braids, pegadas, twists, accesorios dorados).
- No deben usar frases redundantes como "foto de" o "imagen de".
```

## Qué respondió

La IA generó una lista de textos como: "trenzas 1", "trenza bonita", "peinado afro", "logo".

## Qué corregí o rechacé, y por qué

- **Rechacé los textos genéricos o vacíos:** Textos como "trenzas 1" o "foto de peinado" no aportan valor a una persona con discapacidad visual ni mejoran la puntuación de Accesibilidad y SEO en Lighthouse.
- **Corregí con descripciones precisas y contextuales:**
  - *Logo:* "Logotipo oficial de Trenzadora con diseño elegante en tonos dorados y silueta de trenzas africanas".
  - *Hero / Box Braids:* "Trenzas estilo Box Braids con acabado pulido y detalles decorativos".
  - *Trenzas pegadas:* "Trenzas pegadas cornrows con patrones geométricos modernos".
  - *Twists:* "Peinado tradicional africano con trenzas estilizadas y volumen elegante".
  - *Accesorios:* "Trenzas africanas con accesorios dorados y acabado brillante".
  - *Clientas:* "Clienta luciendo trenzas africanas impecables realizadas en Trenzadora".
- Se actualizaron todos los metadatos `_wp_attachment_image_alt` en la base de datos de WordPress para que ninguna imagen quede sin texto alternativo.
