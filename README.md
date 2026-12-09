# Valhalla

Landing page responsive para presentar servicios de auditoría de software, preguntas frecuentes, testimonios y planes.

## Información del proyecto

- **Estudiante:** Wilmer Camargo
- **Clan:** Turing
- **Cohorte:** 8

## Enlaces

- **Repositorio:** [https://github.com/wiliend69/valhalla-landing-Wilmer-Camargo](#)
- **Sitio publicado:** [https://wiliend69.github.io/valhalla-landing-Wilmer-Camargo/](#)

## Decisiones técnicas

1. **Estructura semántica:** usé `header`, `nav`, `main`, `section`, `article`, `aside` y `footer` para separar las partes de la página según su propósito. Esto facilita recorrer el contenido y reconocer sus regiones, tanto para las personas como para las tecnologías de asistencia.
2. **Flexbox y Grid según el contenido:** usé Flexbox para alinear elementos de una sola dimensión, como la navegación, el formulario principal y las filas de tarjetas. Para las secciones de servicios y precios usé Grid, porque permite organizar varias tarjetas en columnas y pasar a una sola columna en pantallas pequeñas.
3. **Interacciones sin JavaScript propio:** el menú móvil y las preguntas frecuentes usan los elementos nativos `details` y `summary`, que se abren y cierran sin código adicional. Para navegar entre testimonios usé enlaces a cada tarjeta junto con desplazamiento horizontal y `scroll-snap`.

## Plus realizados

- Navegación móvil desplegable y menú de escritorio adaptados al ancho de pantalla.
- Preguntas frecuentes desplegables, formulario de suscripción con validación nativa del correo y navegación horizontal entre testimonios.
- Tarjetas de servicios y precios con distribución adaptable.
- **Framework (Plus A): Tailwind CSS.** Lo elegí porque sus utilidades y puntos de quiebre responsivos permiten construir y ajustar los diseños directamente en el HTML, y personalicé colores y tipografía para mantener una presentación consistente.

## Capturas

### Página en móvil (375 px)

![Captura de la página en móvil a 375 px](assets/capturas/pagina-movil-375.png)

### Página en escritorio

![Captura de la página en escritorio](assets/capturas/pagina-escritorio.png)

### Validador W3C

![Captura del resultado del validador W3C](assets/capturas/validador-w3c.png)

El documento valida según el esquema HTML usado por Nu Html Checker y no presenta errores. El reporte muestra tres avisos por artículos de testimonios sin encabezado y mensajes informativos por la barra final en algunos elementos `img`.
