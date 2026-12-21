# Chaw Fan

Sitio de un restaurante de cocina china para el curso de Desarrollo Web de Coderhouse.

[Visitar Chaw Fan](https://santi-sv.github.io/proyecto-desarrollo-web/) · [Ver la carta](https://santi-sv.github.io/proyecto-desarrollo-web/pages/sobre-mi.html) · [Código de esta entrega (`gh-pages`)](https://github.com/Santi-sv/proyecto-desarrollo-web/tree/gh-pages)

## CSS Grid y media queries

Las páginas elegidas para la entrega son Inicio (`index.html`) y Menú (`pages/sobre-mi.html`). Comparten `styles/styles.css` con Sucursales, Promociones y Contacto. Las cinco páginas usan `styles/pie-horizontal.css` para el pie compartido.

- En celular, las secciones ocupan el ancho disponible y los platos se muestran de a uno. El índice tiene botones grandes con el nombre y el dibujo de cada categoría.
- A partir de 640 px, la foto y la descripción de cada plato se ubican lado a lado. Desde 768 px, los enlaces de la cabecera se alinean en una fila.
- A partir de 1024 px, la historia del restaurante se distribuye en dos columnas y la carta muestra dos o tres platos por fila. El combo conserva su foto junto a la descripción.
- `grid-template-areas` organiza la foto y el texto de la historia de Inicio y de las tarjetas de Menú. Las columnas usan `fr` para repartir el espacio disponible. Flexbox distribuye la navegación principal, los botones y los enlaces dentro del pie. Grid y Flexbox usan `gap` para separar los elementos.

## Cómo probarlo

Abrí el sitio y cambiá el ancho de la ventana de 1023 a 1024 px para ver el cambio de distribución. En Menú, elegí una categoría y usá el enlace de regreso. En Promociones, el botón del Combo Parejas lleva a ese mismo producto en la carta.

Para verlo localmente con todos los íconos SVG, abrí la carpeta del proyecto en VS Code y usá Live Server desde `index.html`. Las fotos WebP y los íconos están en el proyecto. Las fuentes de Google Fonts requieren conexión.

## Alcance académico

Los precios están expresados en pesos argentinos. Los datos comerciales, teléfonos, direcciones y beneficios son ilustrativos. Las imágenes del restaurante, los platos y las bebidas se generaron con IA para este ejercicio. Las gráficas de promociones bancarias se hicieron con CSS.

## Referencias de precios

Precios orientativos de Chaw Fan en ARS, revisados el 20 de diciembre de 2026. Usamos cartas de Buenos Aires como referencia, no copiamos una carta completa. Para bebidas menos comunes, como el baijiu o el Shaoxing, estimamos el precio por comparación con otras bebidas de la misma categoría.

- [Shanghai Express](https://comidachina.com.ar/): platos al wok, entradas y combos.
- [PIBÄ Barrio Chino](https://piba.com.ar/pages/menu-barrio-chino): aguas, gaseosas y limonadas.
- [Yatai Yatoi Palermo](https://www.yataiyatoi.com/cartaqr/carta-qr-yatai-palermo.pdf#page=4): cerveza importada, cócteles y vinos por copa.

El Combo Parejas cuesta $54.000. Por separado: dos Chaw Fan Clásicos de $22.000 y cuatro empanadas de $4.500 suman $62.000. El ahorro es de $8.000.

## Créditos de las imágenes de bebidas archivadas

Estas fotos de una revisión anterior se conservan en el repositorio, pero ya no se muestran en la carta. No son fotos tomadas en el restaurante ficticio. Se adaptaron mediante reencuadre, ajustes suaves de color, extensión desenfocada en algunas imágenes y compresión WebP. Las adaptaciones conservan la respectiva licencia.

- [Té frío con limón y menta servido en Hong Kong](https://commons.wikimedia.org/wiki/File:Iced_tea_with_mint_and_lemon.jpg): Peachyeung316, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- [Vaso de jugo de caña de azúcar con hielo](https://commons.wikimedia.org/wiki/File:Glass_of_sugarcane_juice.jpg): Fgnievinski, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- [Soda con limón en salmuera y hielo, al estilo de Hong Kong](https://commons.wikimedia.org/wiki/File:Salted_Lemon_7_Up.jpg): Neodymium+Nd, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- [Copa de baijiu, destilado chino](https://commons.wikimedia.org/wiki/File:Jiugui.jpg): Badagnani, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
- [Vino de arroz Shaoxing servido en vaso](https://commons.wikimedia.org/wiki/File:Shaoxing_wine_in_a_glass_by_udono_in_Tokyo.jpg): udono, [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/).
- [Cerveza Tsingtao Lager en botella y vaso](https://commons.wikimedia.org/wiki/File:Bottle_and_glas_of_Chinese_Tsingtao_beer.jpg): Derbrauni, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
