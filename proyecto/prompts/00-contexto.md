# 00 - Contexto del Emprendimiento y Reglas del Proyecto

Este documento reúne el contexto inicial, las reglas técnicas y las instrucciones base entregadas a la inteligencia artificial para el desarrollo del sitio web de **Trenzadora – Belleza en Trenzas Africanas**.

---

## 1. Contexto del Emprendimiento

- **Nombre del negocio:** Trenzadora – Belleza en Trenzas Africanas
- **Rubro:** Servicios especializados de peinados y trenzas africanas (Box Braids clásicas, trenzas pegadas / cornrows, twists senegaleses, trenzas tribales, cuidado y mantenimiento capilar).
- **Público objetivo:** Mujeres, jóvenes y niñas que buscan proteger su cabello natural mediante peinados protectores estéticos, duraderos y profesionales.
- **Propuesta de valor:** Arte, técnica ancestral y dedicación con un enfoque prioritario en la salud capilar y la personalización de cada estilo.
- **Identidad visual:**
  - **Beige suave / Marfil (`#F5F5DC` / `#FDFBF7`):** Fondo cálido, limpio y luminoso.
  - **Marrón oscuro tierra (`#3B2219` / `#271710`):** Elegancia, raíz y conexión con la tradición africana.
  - **Dorado (`#D4AF37`):** Acento visual que evoca brillo, valor y sofisticación.
- **Sitio publicado en producción:** https://proyectotrenzadora.infinityfree.io/
- **Entorno de desarrollo local:** LocalWP (`http://proyectotrenzadora.local/`)

---

## 2. Reglas Técnicas y Restricciones del Proyecto

1. **Camino seleccionado:** Camino 1 (Tema descargado oficial del repositorio de WordPress: **Twenty Twenty-Five**).
2. **Prohibición estricta de constructores visuales pesados:** No usar Elementor, Divi ni maquetadores de pago; el sitio debe construirse con bloques nativos de WordPress (Gutenberg / FSE).
3. **Optimización y velocidad:** Todo el contenido debe ser liviano para funcionar de forma estable en el hosting gratuito (InfinityFree) y alcanzar puntuaciones en verde en Lighthouse móvil.
4. **Respeto a la identidad temática:** Toda la información, textos e imágenes deben pertenecer estrictamente a trenzas africanas (prohibido utilizar contenidos ajenos como postres o temas genéricos).
5. **Navegación clara:** Estructura basada en 5 páginas clave: Inicio, Servicios, Nosotros, Blog y Contacto, sumando las páginas legales obligatorias (Privacidad y Cookies).

---

## Prompt 1: Contexto inicial y definición del proyecto

```markdown
Actúa como un diseñador y desarrollador web experto en WordPress. Estoy construyendo el sitio web para mi emprendimiento llamado "Trenzadora – Belleza en Trenzas Africanas", publicado en InfinityFree y desarrollado en LocalWP.

Quiero que me ayudes a estructurar el sitio bajo las siguientes condiciones:
1. No utilices constructores visuales como Elementor; todo debe ser con bloques nativos de WordPress.
2. Utiliza la identidad visual de la marca: marrón oscuro (#3B2219), beige suave (#F5F5DC) y dorado (#D4AF37).
3. El tema a utilizar es el tema oficial Twenty Twenty-Five (Camino 1).
4. El contenido debe centrarse en peinados reales: Box Braids, cornrows, twists y cuidado del cabello.
5. Necesito que el sitio cargue rápido y se adapte perfectamente a teléfonos móviles.
```

## Qué respondió

La IA generó una propuesta inicial de estructura de contenidos basada en bloques nativos, sugiriendo una paleta de colores CSS compatible con el tema Twenty Twenty-Five, un menú de navegación claro con 5 páginas y una lista de peinados recomendados para exhibir en el Home.

## Qué corregí o rechacé, y por qué

- **Rechacé** la sugerencia inicial de la IA de instalar un plugin adicional de tipografías externas de Google Fonts, ya que realizar peticiones a servidores externos ralentiza la carga en dispositivos móviles y afecta el rendimiento en Lighthouse. Decidí utilizar las fuentes del sistema optimizadas que ya incluye Twenty Twenty-Five.
- **Corregí** la inclusión de una sección de "compra directa de productos capilares con carrito", ya que el encargo del curso prohíbe tiendas virtuales y pasarelas de pago en esta etapa, enfocando el proyecto 100% en cotización y asesoría de servicios.
