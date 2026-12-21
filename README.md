# Chaw Fan

Sitio de un restaurante de cocina china para el curso de Desarrollo Web de Coderhouse.

[Visitar Chaw Fan](https://santi-sv.github.io/proyecto-desarrollo-web/) · [Ver la carta](https://santi-sv.github.io/proyecto-desarrollo-web/pages/sobre-mi.html)

## CSS Grid y media queries

Las páginas elegidas para la entrega son Inicio (`index.html`) y Menú (`pages/sobre-mi.html`). Comparten la hoja de estilos `styles/styles.css` con Sucursales, Promociones y Contacto.

- En celular, las secciones ocupan el ancho disponible y los platos se muestran de a uno. El índice tiene botones grandes con el nombre y el dibujo de cada categoría.
- A partir de 640 px, la foto y la descripción de cada plato se ubican lado a lado. Desde 768 px, los enlaces de la cabecera se alinean en una fila.
- A partir de 1024 px, la historia del restaurante se distribuye en dos columnas y la carta muestra dos o tres platos por fila. El combo conserva su foto junto a la descripción.
- Las áreas de Grid organizan el texto y las imágenes. Las columnas usan fracciones del espacio disponible. Flexbox distribuye los enlaces, los botones y el pie. En ambos casos se utiliza `gap` para separar los elementos.

## Cómo probarlo

Abrí el sitio y cambiá el ancho de la ventana de 1023 a 1024 px para ver el cambio de distribución. En Menú, elegí una categoría y usá el enlace de regreso. En Promociones, el botón del Combo Parejas lleva a ese mismo producto en la carta.

Para verlo localmente con todos los íconos SVG, abrí la carpeta del proyecto en VS Code y usá Live Server desde `index.html`. Las fotos WebP y los íconos están en el proyecto. Las fuentes de Google Fonts requieren conexión.

## Alcance académico

Los precios están expresados en pesos argentinos. Los datos comerciales, teléfonos, direcciones y beneficios son ilustrativos. Las imágenes del restaurante y los platos se generaron con IA para este ejercicio. Las bebidas se representan con ilustraciones SVG propias. Las gráficas de promociones bancarias se hicieron con CSS.

## Referencias de precios

Precios orientativos de Chaw Fan en ARS, revisados el 20 de diciembre de 2026. Usamos cartas de Buenos Aires como referencia, no copiamos una carta completa. Para bebidas menos comunes, como el baijiu o el Shaoxing, estimamos el precio por comparación con otras bebidas de la misma categoría.

- [Shanghai Express](https://comidachina.com.ar/): platos al wok, entradas y combos.
- [PIBÄ Barrio Chino](https://piba.com.ar/pages/menu-barrio-chino): aguas, gaseosas y limonadas.
- [Yatai Yatoi Palermo](https://www.yataiyatoi.com/cartaqr/carta-qr-yatai-palermo.pdf#page=4): cerveza importada, cócteles y vinos por copa.

El Combo Parejas cuesta $54.000. Por separado: dos Chaw Fan Clásicos de $22.000 y cuatro empanadas de $4.500 suman $62.000. El ahorro es de $8.000.
