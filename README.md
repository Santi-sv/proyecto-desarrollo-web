# Chaw Fan — Pre-entrega 3

Proyecto académico de desarrollo web: sitio de gastronomía china realizado con HTML5 semántico y CSS3. Se conserva el contenido, los precios y los datos de las entregas anteriores. No utiliza JavaScript, frameworks ni librerías de componentes.

## Visualización

Descargar o clonar el repositorio y abrir `index.html` en un navegador. La navegación funciona mediante rutas relativas. Todas las imágenes se guardan en `img/` en formato WebP; únicamente las fuentes de Google Fonts y los enlaces para compartir requieren conexión a internet. Las fuentes tienen alternativas genéricas.

## Estructura

- `index.html`: Inicio.
- `pages/menu.html`: Menú.
- `pages/sucursales.html`: Sucursales.
- `pages/promociones.html`: Promociones.
- `pages/contacto.html`: Contacto.
- `styles/styles.css`: hoja de estilos externa compartida y organizada mediante comentarios.
- `img/`: imágenes optimizadas.

## Identidad visual

Rojo #A51018, negro #101010, dorado #F4C34F y crema #FFF3DF. Tipografías Montserrat y Nunito Sans, con fallback `sans-serif`. Se aplica Flexbox, CSS Grid, Media Queries, jerarquía tipográfica y selectores de clases, sin estilos en línea ni `!important`.

## Cómo está hecho

Cada página usa `header` y `nav` para la navegación, `main` para el contenido, `section` para agrupar temas, `article` para tarjetas y `footer` para el pie. La hoja de estilos define la paleta, la tipografía, el modelo de caja y los fondos. Flexbox alinea la cabecera y el contenido de las tarjetas; Grid organiza las columnas. Las Media Queries cambian la distribución a partir de 640 y 900 píxeles.

## Imágenes y alcance académico

El logo y las imágenes de platos, inauguración, salón, oficina y envases son representaciones conceptuales generadas con IA para este ejercicio. No son registros de personas, locales ni acontecimientos reales. Las gráficas de beneficios bancarios están realizadas con CSS y no representan tarjetas oficiales. Los datos comerciales se conservan como contenido académico y deben verificarse antes de cualquier uso comercial.
