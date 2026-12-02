# 01 - Prompts para la Construcción del Home

Este documento registra los prompts utilizados para diseñar, maquetar y pulir la página de Inicio (Home) de **Trenzadora**, garantizando que cumpla con el prototipo de Stitch, la prueba de los 5 segundos y la adaptabilidad móvil.

---

## Prompt 1: Estructura del Hero y Propuesta de Valor (Prueba de los 5 segundos)

```markdown
Necesito maquetar la sección Hero (portada superior) de mi página de Inicio para Trenzadora en WordPress usando bloques nativos.

Requisitos estrictos:
1. En pantalla móvil, la persona debe entender en menos de 5 segundos qué ofrece el emprendimiento sin necesidad de hacer scroll.
2. Debe tener un título H1 claro, un subtítulo que explique los beneficios, un llamado a la acción (botón principal) para agendar cita o contactar por WhatsApp, y un botón secundario para ver trabajos.
3. Debe mostrar una fotografía real de peinado con trenzas africanas.
4. Aplica los colores de la marca: fondo beige (#FDFBF7), texto marrón (#3B2219) y acentos dorados (#D4AF37).
Entrega el código de bloques listo para insertar.
```

## Qué respondió

La IA proporcionó un bloque de columnas con un título "Trenzas Africanas Únicas", un botón genérico "Comprar" y una imagen de relleno.

## Qué corregí o rechacé, y por qué

- **Corregí el texto del botón:** Cambié "Comprar" por "Agendar Cita / Cotizar" enlazado a la página de Contacto, ya que Trenzadora ofrece servicios profesionales de peinado y no venta de productos por catálogo en esta fase.
- **Corregí el título H1 y la propuesta de valor:** El título inicial era muy genérico ("Trenzas Africanas Únicas"). Lo ajusté a: *"Belleza, Estilo y Tradición en Cada Trenza"*, incorporando una etiqueta superior dorada *"⭐ Especialistas en Trenzas Africanas y Cuidado Capilar"* para que el visitante identifique instantáneamente el servicio y el rubro al primer vistazo.
- **Rechacé la disposición vertical en desktop:** Obligué a que en pantallas medianas y grandes la imagen y el texto se distribuyan en 2 columnas equilibradas (55% texto / 45% imagen), asegurando que en celular la columna de texto y botones aparezca primero.

---

## Prompt 2: Secciones de Beneficios y Servicios Principales

```markdown
Para continuar el Home según el prototipo de Stitch, genera las siguientes dos secciones:
1. "Por qué elegir Trenzadora": 3 columnas de beneficios que resalten la salud capilar, la precisión técnica y los estilos personalizados.
2. "Nuestros Servicios Principales": 3 tarjetas con imágenes de Box Braids, Trenzas Pegadas y Twists, cada una con un breve resumen y enlace hacia la página de Servicios.
Todo debe estar integrado con bloques nativos de WordPress, sin plugins de constructores.
```

## Qué respondió

La IA entregó bloques de columnas con tarjetas en fondo gris y textos técnicos sobre peluquería en general.

## Qué corregí o rechacé, y por qué

- **Corregí los colores de las tarjetas:** Cambié el fondo gris por un tono marfil cálido (`#F9F6F0`) con bordes suaves redondeados (`12px`) y tipografía en marrón tierra, respetando la coherencia con el Hero.
- **Rechacé descripciones genéricas:** La IA había sugerido "peinados modernos para toda ocasión". Lo reemplacé por descripciones concretas y fidedignas del trabajo de trenzado: *"Particiones limpias, simetría perfecta y sellado profesional para que tus trenzas luzcan impecables por semanas"*.

---

## Prompt 3: Galería Interactiva con Lightbox (Extra para el 7,0) y Llamado a la Acción

```markdown
Para la sección final del Home necesito:
1. Una galería fotográfica de 6 imágenes de peinados reales de Trenzadora (Box Braids, cornrows, twists) que incluya ampliación interactiva en pantalla completa (Lightbox nativo de WordPress 6.7+).
2. Un bloque final de Llamado a la Acción (CTA) con fondo marrón oscuro (#3B2219), texto beige claro y un botón dorado (#D4AF37) que invite a reservar o consultar.
3. Asegura que todas las imágenes tengan textos alternativos descriptivos.
```

## Qué respondió

La IA sugirió instalar un plugin externo de galería o usar JavaScript personalizado para el popup de las imágenes.

## Qué corregí o rechacé, y por qué

- **Rechacé la instalación de un plugin pesado o scripts externos:** Utilizar plugins externos o bibliotecas pesadas de jQuery para lightboxes degrada la velocidad de carga en InfinityFree. En su lugar, utilicé la funcionalidad nativa de WordPress (`"lightbox":{"enabled":true}`) integrada en los bloques `wp:image` y `wp:gallery`. Esto garantiza cero sobrecarga de JavaScript, excelente rendimiento en móviles y total cumplimiento del indicador 10 (Extra para el 7,0).
