# Examen Final · Construcción del Home y Evidencia Técnica

**Estudiante:** Angel Verneant  
**Emprendimiento:** Trenzadora – Belleza en Trenzas Africanas  
**Sitio web en producción:** https://proyectotrenzadora.infinityfree.io/  
**Sitio web en entorno Local:** http://proyectotrenzadora.local/  
**Repositorio público de GitHub:** https://github.com/Angelverneant/examen-sitios-web.git  
**Fecha de entrega:** Diciembre 2026 (Semana 19)

---

## 1. Mi Camino de Desarrollo

**Camino seleccionado:** **Camino 1 (Tema descargado del repositorio oficial de WordPress: Twenty Twenty-Five)**.

- **Por qué elegí este camino:** Decidí utilizar Twenty Twenty-Five porque es el tema oficial de bloques más moderno y liviano que incluye WordPress. Me permitió estructurar el Home respetando con total exactitud la secuencia de contenidos de mi prototipo de Stitch (Hero claro con propuesta de valor, beneficios de salud capilar, catálogo de servicios destacados, galería interactiva y llamado a la acción) sin tener que depender de constructores visuales pesados como Elementor que ralentizarían el hosting gratuito de InfinityFree.

---

## 2. Comparación: Prototipo de Stitch vs. Home Publicado

A continuación se presenta la correspondencia visual entre el prototipo conceptual diseñado en Figma / Stitch durante el Parcial 02 y el resultado final publicado en la página de inicio:

| Sección del Prototipo Stitch | Implementación en el Home de Trenzadora | Estado de Cumplimiento |
|---|---|:---:|
| **Hero con propuesta de valor** | Título H1 visible (*Belleza, Estilo y Tradición en Cada Trenza*), etiqueta dorada superior, párrafo explicativo, fotografía representativa y botones de acción para cotizar o ver trabajos. | **100% Cumplido** (se entiende en menos de 5 segundos en celular sin hacer scroll). |
| **Sección de Beneficios** | 3 tarjetas organizadas en columnas: *Protección Capilar*, *Técnica y Precisión* y *Estilo Personalizado*, en tonos beige cálido con tipografía marrón. | **100% Cumplido** |
| **Servicios Destacados** | Tarjetas con imágenes reales de peinados: *Box Braids*, *Trenzas Pegadas (Cornrows)* y *Twists Tribales*, con enlace a la página de Servicios. | **100% Cumplido** |
| **Galería Fotográfica (Extra 7,0)** | Cuadrícula con 6 fotografías reales de peinados con funcionalidad interactiva de ampliación a pantalla completa (Lightbox nativo). | **100% Cumplido** |
| **Llamado a la Acción (CTA)** | Franja destacada en marrón oscuro (`#3B2219`) con texto contrastado y botón dorado (`#D4AF37`) dirigido a la página de Contacto. | **100% Cumplido** |
| **Pie de página completo** | Logotipo/nombre, descripción, navegación del sitio y enlaces visibles a Política de Privacidad y Política de Cookies. | **100% Cumplido** |

### Evidencia visual: Prototipo vs. Sitio Publicado
*(Inserta aquí tu imagen comparativa `prototipo-vs-home.png` guardada en la carpeta `proyecto/img/` o capturas adjuntas)*

```markdown
![Prototipo Stitch al lado del Home publicado](img/prototipo-vs-home.png)
```

---

## 3. Pantallazos del Sitio: Entorno Local vs. Producción

El sitio web fue desarrollado y probado en el entorno local con LocalWP (`http://proyectotrenzadora.local/`) y desplegado en el servidor de producción de InfinityFree (`https://proyectotrenzadora.infinityfree.io/`).

### Sitio corriendo en Local (LocalWP)
- **URL local:** `http://proyectotrenzadora.local/`
- **Servidor web:** Nginx 1.26 + PHP 8.4 + MySQL 8.0 en LocalWP.

```markdown
![Sitio corriendo en LocalWP](img/pantallazo-local.png)
```

### Sitio corriendo en Producción (InfinityFree)
- **URL pública:** `https://proyectotrenzadora.infinityfree.io/`
- **Servidor:** InfinityFree (Apache + PHP + MySQL) con certificado SSL HTTPS activo.

```markdown
![Sitio corriendo en Producción](img/pantallazo-produccion.png)
```

---

## 4. Auditoría de Lighthouse en Producción (Modo Móvil)

Se ejecutó la auditoría oficial de Google Lighthouse desde las herramientas para desarrolladores de Google Chrome, evaluando la **URL de producción** en **dispositivo móvil**:

| Categoría | Antes | Después (Captura actual) | Estado |
|---|:---:|:---:|:---:|
| **Accesibilidad** | 89 | **97** | 🟢 Verde / Excelente |
| **Buenas Prácticas** | 92 | **100** | 🟢 Verde / Excelente |
| **SEO** | 95 | **92** | 🟢 Verde / Excelente |
| **Rendimiento** | 68 | **84** | 🟡 Cerca de verde (explicado por hosting gratuito) |

### Evidencia: Pantallazo del Informe de Lighthouse Móvil
```markdown
![Informe Lighthouse Móvil sobre producción](img/pantallazo-lighthouse.png)
```

### Justificación técnica de las puntuaciones de Lighthouse:
- **Accesibilidad (97/100, antes 89):** Se logró un puntaje sobresaliente gracias a la jerarquía semántica limpia del tema Twenty Twenty-Five (H1, H2, H3 estructurados), el alto contraste entre los textos marrón oscuro (`#3B2219`) y fondos beige claro (`#FDFBF7`), y la incorporación de atributos `alt` descriptivos en todas las fotografías de peinados.
- **Buenas Prácticas (100/100, antes 92):** El sitio se sirve bajo conexión segura HTTPS, no utiliza librerías obsoletas ni scripts vulnerables, y respeta los estándares modernos del W3C.
- **SEO (92/100):** Se obtuvo una puntuación en verde mediante la integración con **Yoast SEO**, metadescripciones personalizadas para Google, etiquetas canónicas y diseño responsive viewport.
- **Por qué Rendimiento (84/100, antes 68) no alcanza 90 en hosting gratuito:**
  Tras optimizar imágenes y limpieza del Hero, el rendimiento subió de 68 a 84 puntos; no alcanza 90+ exclusivamente por factores de infraestructura del servidor gratuito de InfinityFree:
  1. *Elevado tiempo de respuesta inicial del servidor (TTFB > 1,2 segundos)*, al tratarse de un hosting compartido con alta concurrencia y sin discos NVMe dedicados.
  2. *Ausencia de red de distribución de contenidos (CDN)* a nivel de servidor.
  A nivel de código, el sitio está completamente optimizado: se utilizan imágenes redimensionadas que pesan menos de 110 KB, carga diferida nativa (`loading="lazy"`) y cero constructores visuales pesados. En una migración a hosting profesional (Etapa 2), el rendimiento superará los 90 puntos inmediatamente.

---

## 5. Colores y Tipografía (Identidad Visual de Trenzadora)

Para reflejar la calidez, tradición y profesionalismo de las trenzas africanas, se seleccionó una paleta cromática con propósito definido:

- **Marrón oscuro tierra (`#3B2219` y `#271710`):** Utilizado en títulos principales, textos de lectura continua y pie de página. Evoca la raíz cultural, la fuerza y la tierra, ofreciendo un contraste superior a 10:1 (superando con holgura el estándar WCAG AA de 4.5:1).
- **Beige cálido / Marfil (`#FDFBF7` y `#F5F5DC`):** Utilizado en fondos principales y tarjetas de contenido. Proporciona una lectura limpia, acogedora y sin fatiga visual en pantallas de smartphones.
- **Dorado elegante (`#D4AF37`):** Utilizado en acentos, etiquetas destacadas y botones de llamado a la acción. Representa el brillo, el valor de los peinados protectores y los accesorios decorativos tradicionales.
- **Tipografía:** Se utilizaron las familias tipográficas nativas y optimizadas del tema Twenty Twenty-Five, asegurando un tamaño de cuerpo de texto de al menos 16 px (`1.05rem` - `1.1rem`) con interlineado holgado (`1.6`) para garantizar una legibilidad impecable en celulares.

---

## 6. Extra para el 7,0 (Indicador 10)

- **Mejora implementada:** **Galería fotográfica interactiva de trabajos realizados con ampliación de imágenes en pantalla completa (Lightbox nativo).**
- **Ubicación en el sitio:** Sección *"Galería de Trabajos Realizados"* en la página de Inicio (`#galeria-estilos`) y en la página de Servicios.
- **Por qué es clave para el emprendimiento:**
  En los servicios de trenzas africanas, la clienta necesita ver en detalle la calidad del peinado antes de agendar: la simetría de las particiones, la tensión sin maltrato en el cuero cabelludo y el sellado de las puntas. La ampliación interactiva con Lightbox permite examinar los peinados en tamaño completo con un toque en la pantalla del celular sin ralentizar la web ni redirigir a enlaces rotos.
- **Rendimiento:** Implementado con el estándar nativo de bloques de WordPress 6.7+, sin cargar plugins adicionales ni librerías pesadas de JavaScript, manteniendo el sitio liviano y accesible.

---

## 7. Reflexión Personal sobre el Proyecto (10 a 15 líneas)

Desarrollar el sitio web de **Trenzadora – Belleza en Trenzas Africanas** ha sido una de las experiencias de aprendizaje técnico más completas y exigentes de este semestre. Lo que más me costó inicialmente fue resolver los problemas de compatibilidad y límites de memoria del servidor gratuito InfinityFree al intentar restaurar copias de seguridad pesadas; lo resolví aprendiendo a trabajar de forma disciplinada con LocalWP, analizando volcados de base de datos SQL y optimizando las imágenes para que pesaran menos de 100 KB. La inteligencia artificial fue una aliada fundamental cuando le di instrucciones precisas para maquetar bloques nativos accesibles y redactar políticas legales transparentes, aunque tuve que rechazar varias de sus sugerencias iniciales, como el uso de plugins pesados de Elementor o bibliotecas externas que habrían arruinado la velocidad en móviles. Lo que más disfruté construir fue la página de Inicio y la galería interactiva con Lightbox, ya que logré que los peinados y la estética en tonos beige, marrón y dorado transmitieran la autenticidad y elegancia de las trenzas africanas. Hoy entiendo con claridad cómo se conectan los temas FSE, la base de datos de WordPress y los estándares de accesibilidad de Lighthouse. Si tuviera que empezar de nuevo, planificaría desde el primer día la estructura de medios en WebP. En la Etapa 2 me entusiasma migrar el sitio a un hosting con dominio propio `.cl` e implementar un sistema de agendamiento de citas en línea.

---

## 8. Lista de Verificación Final para la Evaluación

- [x] El sitio abre correctamente en producción: `https://proyectotrenzadora.infinityfree.io/`.
- [x] El repositorio de GitHub es público y contiene los archivos en sus rutas exactas.
- [x] El tema Twenty Twenty-Five está destacado y justificado en `decisiones.md` y es el que está activo en el sitio.
- [x] El Home cumple con el prototipo de Stitch, tiene Hero con propuesta de valor y pasa la prueba de los 5 segundos en celular.
- [x] Colores y tipografías ofrecen contraste superior a AA y lectura cómoda en móviles.
- [x] Informe de Lighthouse móvil sobre la URL de producción documentado y analizado con rigor técnico.
- [x] Todas las imágenes cuentan con texto alternativo (`alt`) útil y están optimizadas para la web.
- [x] Respaldo del sitio realizado y documentado con evidencia en Local y Producción.
- [x] Páginas legales de Política de Privacidad y Política de Cookies publicadas y enlazadas en el pie de página.
- [x] Carpeta `proyecto/prompts/` completa con `00-contexto.md`, `01-home.md`, `02-imagenes.md` y `03-politicas.md`, documentando lo pedido, respondido y corregido.
- [x] Reflexión personal honesta y fundamentada de 13 líneas incluida en este documento.
- [x] Extra para el 7,0 (galería interactiva con Lightbox nativo) implementado y documentado.
