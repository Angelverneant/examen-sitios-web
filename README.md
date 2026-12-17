# Trenzadora – Belleza en Trenzas Africanas · Examen Final Sitios Web

Proyecto web desarrollado para la evaluación final de la asignatura de Sitios Web (40% del promedio).

- **Sitio publicado en producción:** https://proyectotrenzadora.infinityfree.io/
- **Sitio en entorno de desarrollo Local:** `http://proyectotrenzadora.local/` (LocalWP)
- **Repositorio oficial en GitHub:** https://github.com/Angelverneant/examen-sitios-web.git
- **Emprendimiento:** Trenzadora – Belleza en Trenzas Africanas
- **Tema activo:** Twenty Twenty-Five (Camino 1: tema descargado oficial de WordPress)
- **Estudiante:** Angel Verneant
- **Fecha de entrega:** Miércoles 16 de diciembre de 2026

---

## 1. Contexto del Emprendimiento

**Trenzadora – Belleza en Trenzas Africanas** es un emprendimiento dedicado al arte, diseño y mantenimiento de peinados protectores con trenzas africanas (Box Braids, trenzas pegadas cornrows, twists senegaleses, peinados tribales con accesorios dorados y cuidado capilar profesional).

El sitio web tiene como propósito exhibir el catálogo visual de peinados, transmitir confianza y técnica en el cuidado del cabello natural, y facilitar la cotización y el agendamiento de citas a través de canales directos (formulario interactivo y WhatsApp).

### Identidad visual
- **Beige suave / Marfil (`#FDFBF7` / `#F5F5DC`):** Fondo luminoso, limpio y descansado.
- **Marrón oscuro (`#3B2219` / `#271710`):** Tipografía principal, fuerza, raíz y contraste accesible AA.
- **Dorado (`#D4AF37`):** Color de acento para botones (CTA), etiquetas destacadas y accesorios.

---

## 2. Estructura de Entregables del Examen en el Repositorio

El repositorio está organizado exactamente según la estructura oficial requerida:

```
├── README.md                           <- Este documento con el contexto técnico del proyecto
├── proyecto/
│   ├── decisiones.md                   <- Tema Twenty Twenty-Five destacado al inicio + Extra 7,0
│   ├── examen.md                       <- Camino 1, comparativa Stitch vs Home, pantallazos y reflexión
│   ├── lighthouse.md                   <- Análisis técnico de Lighthouse móvil en producción
│   ├── plan-de-continuidad.md          <- Plan de continuidad para la Etapa 2 del emprendimiento
│   └── prompts/                        <- Evidencia del diálogo y dirección de la IA
│       ├── 00-contexto.md              <- Brief, reglas técnicas y restricciones
│       ├── 01-home.md                  <- Prompts del Hero, secciones, prueba de 5 segundos y correcciones
│       ├── 02-imagenes.md              <- Optimización de imágenes, WebP y textos alternativos ALT
│       └── 03-politicas.md             <- Redacción de políticas legales y pie de página
```

---

## 3. Requisitos Técnicos y Entorno

- **Gestor de contenidos:** WordPress 6.7.x / 7.0.x
- **Tema activo:** **Twenty Twenty-Five** (versión 1.5, tema oficial de bloques FSE de WordPress.org)
- **PHP:** 7.4 / 8.2 / 8.4
- **Servidor web:** Apache / Nginx con reescritura `.htaccess` activa
- **Base de datos:** MySQL 8.0+ / MariaDB 10.4+
- **Plugins utilizados:**
  - **Yoast SEO:** Posicionamiento orgánico, metadescripciones y sitemaps XML.
  - **Forminator:** Formulario de contacto y cotización interactivo.
  - **Loginizer:** Seguridad y protección contra ataques por fuerza bruta.
  - **All-in-One WP Migration / BackWPup:** Copias de seguridad y migración.

---

## 4. Procedimiento de Respaldo y Reinstalación

### Cómo realizar una copia de seguridad
1. En WordPress, acceder a **All-in-One WP Migration > Exportar**.
2. Seleccionar **Exportar a > Archivo**.
3. Descargar el archivo empaquetado `.wpress` (incluye base de datos, temas, plugins y biblioteca de medios).
4. Alternativamente, utilizar **BackWPup** para generar un `.zip` del directorio `wp-content/` y un volcado `.sql` de la base de datos.

### Cómo reinstalar el sitio en otro servidor o en LocalWP
1. Crear una nueva instalación limpia de WordPress en el nuevo servidor o en LocalWP.
2. Instalar y activar el plugin **All-in-One WP Migration**.
3. Ir a **Importar > Importar desde > Archivo** y cargar el archivo `.wpress`.
4. Ir a **Ajustes > Enlaces permanentes** y hacer clic en *Guardar cambios* dos veces para regenerar las reglas del servidor web.
5. Verificar que la página de inicio esté asignada a la portada fija en **Ajustes > Lectura**.

---

## 5. Resumen de Cumplimiento de la Rúbrica (100 Puntos)

| Indicador | Puntos | Estado de Cumplimiento en el Proyecto |
|---|:---:|---|
| **1. Tema seleccionado y destacado en `decisiones.md`** | 10 | Bloque `⭐ Mi tema (destacado)` al inicio con enlace, versión, licencia, FSE y justificación en 4 líneas. |
| **2. Home según prototipo de Stitch** | 15 | Hero con valor en 5 segundos, botones sin scroll en móvil, beneficios, servicios, galería y CTA. |
| **3. Tema funciona para lo que se necesita** | 10 | Configuración de página fija, menús, enlaces operativos, contraste AA de lectura y adaptabilidad móvil. |
| **4. Lighthouse en verde** | 8 | Medición móvil en producción con Accesibilidad (**97**), Buenas Prácticas (**100**) y SEO (**92**) en verde; Rendimiento subió de 68 a **84** (explicado por hosting gratuito). |
| **5. Optimización de imágenes** | 10 | Imágenes en resoluciones acordes (<110 KB), carga diferida nativa y 100% con atributos ALT descriptivos. |
| **6. Respaldo y pantallazos** | 8 | Copia `.wpress` verificada, con evidencias del sitio en LocalWP y Producción en `examen.md`. |
| **7. Páginas legales (privacidad y cookies)** | 6 | Páginas publicadas en `/politica-de-privacidad/` y `/politica-de-cookies/`, enlazadas en el pie de página. |
| **8. Prompts en `.md`** | 15 | Carpeta `proyecto/prompts/` con 4 archivos detallando lo pedido, lo respondido y lo corregido. |
| **9. Reflexión sobre el proyecto** | 10 | Reflexión en primera persona de 13 líneas en `examen.md` abordando dificultades, aprendizajes con IA y futuro. |
| **10. Extra para el 7,0** | 8 | Galería fotográfica interactiva con ampliación de imagen en pantalla completa (**Lightbox nativo**) documentada en `decisiones.md`. |
| **TOTAL** | **100** | **Objetivo de calificación: 7,0** |
