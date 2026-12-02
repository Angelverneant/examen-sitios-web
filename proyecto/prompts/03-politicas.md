# 03 - Prompts para Páginas Legales (Privacidad y Cookies)

Este documento detalla los prompts utilizados para redactar y estructurar las páginas legales obligatorias de **Trenzadora**: Política de Privacidad y Política de Cookies, así como su integración en el pie de página.

---

## Prompt 1: Redacción de la Política de Privacidad específica para Trenzadora

```markdown
Redacta el contenido para la página de Política de Privacidad de mi sitio web "Trenzadora – Belleza en Trenzas Africanas".

Debe responder estrictamente a las características reales de mi sitio:
1. Qué datos se recogen a través del formulario de contacto (Nombre, Correo electrónico, Teléfono/WhatsApp, Mensaje sobre el tipo de trenza solicitado).
2. Para qué se usan esos datos (responder consultas, cotizar servicios y coordinar citas de peinado).
3. Quién ve los datos (únicamente la trenzadora responsable, sin cederlos ni venderlos a terceros).
4. Cuánto tiempo se conservan (solo el tiempo necesario para la atención de la consulta o prestación del servicio).
5. Cuáles son los derechos de la persona usuaria y cómo ejercerlos.
Usa un lenguaje claro, honesto, profesional y en español.
```

## Qué respondió

La IA generó una plantilla legal estándar europea con cláusulas genéricas sobre transferencias internacionales a servidores de Estados Unidos, pagos con tarjeta de crédito y encargados de tratamiento automatizado.

## Qué corregí o rechacé, y por qué

- **Rechacé las cláusulas sobre pagos y transferencias internacionales:** Mi sitio no cuenta con pasarelas de pago, no almacena datos bancarios ni envía información a corporaciones transnacionales. Dejar ese texto habría sido falso para el proyecto y contrario a la rúbrica del examen.
- **Ajusté el texto a la realidad del emprendimiento:** Redacté una política transparente y directa donde se declara con honestidad que los datos recabados en el formulario de contacto o WhatsApp son utilizados única y exclusivamente por la trenzadora para responder cotizaciones y agendar turnos, eliminándose a petición de la clienta.

---

## Prompt 2: Redacción de la Política de Cookies e Integración en el Footer

```markdown
Redacta la página de Política de Cookies para Trenzadora y el código de bloques para el pie de página (footer) del tema Twenty Twenty-Five.

Requisitos:
1. Explicar qué cookies usa realmente el sitio (cookies técnicas de WordPress para la navegación, cookies de seguridad para evitar spam en el formulario).
2. Declarar de manera explícita que NO se utilizan cookies publicitarias de seguimiento invasivo.
3. Indicar cómo borrarlas o bloquearlas desde los principales navegadores (Chrome, Firefox, Safari, Edge).
4. Diseñar un pie de página completo que enlace a Política de Privacidad y Política de Cookies, además de las páginas principales del sitio.
```

## Qué respondió

La IA sugirió instalar un plugin de aviso de cookies (banner flotante) con bloqueo de scripts y un footer básico con "Designed with WordPress".

## Qué corregí o rechacé, y por qué

- **Rechacé el banner invasivo de cookies:** Dado que el sitio web utiliza exclusivamente cookies técnicas y de seguridad esenciales para el funcionamiento de WordPress (sin analítica externa invasiva ni píxeles publicitarios de Meta/Google Ads), no se requiere un plugin bloqueador que aumente el tiempo de carga en móviles. Es suficiente y técnicamente correcto informar con total transparencia a través de una página dedicada accesible desde el pie.
- **Corregí y personalicé el Footer del tema:** Modifiqué la plantilla `parts/footer.html` de Twenty Twenty-Five para eliminar los enlaces genéricos de demostración del tema ("Shop", "Patterns", "Events") y sustituirlos por la identidad de Trenzadora, la navegación del sitio y los enlaces directos y visibles a `Política de Privacidad` y `Política de Cookies`.
