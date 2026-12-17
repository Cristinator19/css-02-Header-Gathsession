# GathSession · Header y hero

**[Ver GathSession en GitHub Pages](https://cristinator19.github.io/css-02-Header-Gathsession/)**

He maquetado la cabecera y la sección de presentación de GathSession con HTML y CSS. Para esta segunda entrega de CSS de Conquer Blocks tomé como referencia el diseño de escritorio de **1920 × 1080 px** del PDF.

![Portada de GathSession con el menú, el título y los enlaces a la izquierda y cinco retratos sobre fondos de colores a la derecha](docs/gathsession.webp)

## Cómo ver el proyecto

Descarga o clona el repositorio y abre [index.html](index.html) en el navegador. Las imágenes y las fuentes se cargan desde la carpeta `assets`, así que puedes verlo sin conexión.

Pasa el ratón por los enlaces o recórrelos con la tecla **Tab** para comprobar cómo cambian el menú, el botón «Get Started» y la flecha de «Learn More».

## Cómo resolví la maquetación

- **Cabecera y contenido.** Usé Flexbox para alinear el logotipo y la navegación, los enlaces principales y los tres iconos con sus textos. Con CSS Grid dividí la presentación en dos columnas.
- **Galería.** Organicé las cinco fotos en una cuadrícula de tres columnas. Para que los retratos altos midieran 509 px, combiné una fila de 240 px, otra de 237 px y los 32 px de separación. Reservé la tercera columna completa para el último retrato y lo centré con `align-self: center`.
- **Fondos.** Las fotos tienen transparencia, así que pude aplicar los colores y las esquinas redondeadas directamente a cada imagen. Dibujé los dos círculos con `::before` y `::after` y los coloqué detrás de la galería.

## Alcance

Es una maqueta estática de una sola página. Los enlaces con `#` son provisionales. En ventanas de 1100 px de ancho o menos, la galería pasa debajo del texto y conserva los cinco retratos en tres columnas. En móvil también se reorganizan el menú y los enlaces principales.

## Recursos

El logotipo, los iconos SVG y los cinco retratos proceden del PDF del ejercicio. Convertí las fotos a WebP y utilicé Poppins en toda la página, incluido el título. Los tres pesos de la fuente (400, 500 y 700) se distribuyen con su [licencia SIL Open Font License](assets/fonts/OFL.txt).
