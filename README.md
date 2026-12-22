# Práctica 4.4 Adaptación y ampliación de una interfaz web con Bootstrap

En esta práctica utilizaremos **Bootstrap** para adaptar y ampliar la interfaz web desarrollada en las prácticas anteriores. Partiremos de la estructura creada con Flexbox y CSS Grid y del diseño de la sección Hero de las prácticas anteriores.

El objetivo será aplicar el sistema de rejilla de Bootstrap, sus componentes y clases de utilidad para conseguir una interfaz responsive, coherente con el diseño original y más fácil de mantener.

Esta práctica servirá de preparación para el segundo proyecto trimestral evaluable del módulo de Desarrollo de Interfaces.

## Parte 1 Adaptación de la interfaz anterior a Bootstrap

Incorpora Bootstrap al proyecto, mediante CDN o archivos locales, siguiendo su [documentación oficial](https://getbootstrap.com/docs/5.3/getting-started/introduction/). Añade también el archivo JavaScript de Bootstrap (`bootstrap.bundle.min.js`) para utilizar sus componentes interactivos posteriormente. No será necesario programar JavaScript propio en esta práctica.

### Menú de navegación

Adapta el menú de navegación anterior utilizando el componente **Navbar** de Bootstrap. Deberá contener:

- Logotipo SVG y nombre identificativo del sitio.
- Al menos cuatro enlaces relacionados con la temática, dos de ellos a secciones de la propia página.
- Al menos un menú desplegable (*dropdown*).
- Un menú que se pueda contraer y desplegar en pantallas pequeñas.
- Una cabecera o menú que permanezca visible al hacer scroll.

Mantén el aspecto visual del menú diseñado en las prácticas anteriores.

### Sección Hero

Adapta a Bootstrap la **Hero Section**. Utiliza el diseño de Figma como referencia para implementarla.

- Mantén el título, subtítulo, recursos gráficos y botones de llamada a la acción (CTA).
- Utiliza clases de Bootstrap para los botones, la distribución, la alineación y los espaciados.
- Asegúrate de que al menos uno de los CTA dirija a una sección o contenido real de la web.

La sección Hero deberá adaptarse al ancho de pantalla sin perder su identidad visual.

### Contenido principal y pie de página

- Utiliza el sistema de rejilla de Bootstrap (`container` o `container-fluid`, `row` y `col-*`) para organizar la estructura general de la página.
- Adapta las tarjetas de contenido de la *práctica 4.2* mediante el componente **Card** de Bootstrap y distribúyelas utilizando su rejilla.
- Conserva o adapta el contenido complementario o barra lateral (`aside`).
- Adapta el pie de página utilizando la rejilla y las clases de utilidad de Bootstrap. Incluye información básica y enlaces secundarios o iconos de redes sociales.

### Personalización del diseño

Mantén la hoja de estilos CSS propia simplificándola todo lo posible y eliminando las reglas CSS redundantes o que hayan dejado de utilizarse.

Utilízala para conservar la identidad visual del proyecto (colores, tipografías, bordes, fondos, etc.). Sustituye por clases de Bootstrap aquellas reglas de maquetación y espaciado que ya no resulten necesarias. 

> Carga la hoja de estilos propia después de la de Bootstrap para permitir su personalización.

## Parte 2 Ampliación de la interfaz con componentes Bootstrap

Sobre la página adaptada en la parte anterior, incorpora los siguientes elementos.

### Diseño responsive con la rejilla de Bootstrap

Reorganiza el contenido principal y el contenido complementario utilizando la rejilla de Bootstrap, de manera que se cumpla la siguiente distribución:

| Tamaño de pantalla | Distribución |
|---|---|
| XS y SM (menos de 768 px) | Una columna. |
| MD y LG (768–1199 px) | Dos columnas. |
| XL y XXL (a partir de 1200 px) | Tres columnas, una de ellas destinada a la barra lateral. |

La barra lateral deberá ocultarse en pantallas inferiores a XL. No deberá contener información imprescindible para utilizar la web.

La cabecera, la sección Hero y el pie de página pueden ocupar todo el ancho disponible. La distribución de las tres columnas se refiere a la zona de contenidos de la página.

![](media/rejillas_boostrap.png) 

### Tabla de datos

Incorpora una tabla de Bootstrap con al menos **10 filas de datos**, relacionados con la temática de la web. Por ejemplo, productos, precios, reservas, películas, horarios o estadísticas.

- Utiliza clases como `table`, `table-striped` o `table-hover`.
- Adapta la tabla a pantallas pequeñas mediante un contenedor responsive (`table-responsive`).

Por ahora, los datos serán estáticos. En una práctica posterior se sustituirán o ampliarán con datos obtenidos desde una API externa.

### Carrusel de imágenes

Incorpora un **Carousel** de Bootstrap con varias imágenes relacionadas con la temática.

- Utiliza imágenes de tamaño o proporciones coherentes.
- Incluye controles de navegación e indicadores.
- Añade títulos o descripciones cuando aporten información relevante.

Puedes situarlo en una sección independiente o integrarlo en una zona de la web donde tenga sentido, conservando el diseño y los CTA de la sección Hero.

### Formulario

Añade en una de las columnas un **formulario** relacionado con la finalidad de tu web (contacto, registro, reserva, búsqueda avanzada, etc.).

- Incluye al menos **seis elementos** variados de formulario, contando el botón de envío.
    - Campos de texto (`input text`, `email`, `password`…)
    - Selectores (`select`)
    - Checkboxes o radio buttons
    - Textarea
    - Botón de envío
- Utiliza diferentes tipos de controles y las clases de Bootstrap correspondientes.
- Etiqueta correctamente los campos mediante `label`.
- Utiliza la validación nativa de HTML mediante atributos como `required`, `type="email"` o `minlength`, según corresponda.

El formulario todavía no necesita enviar ni almacenar información real. Solo se comprobará su diseño y la validación de los datos introducidos.

### Sección de características o servicios

Añade, antes del pie de página, un bloque de tres elementos que presente características, servicios, ventajas o funcionalidades de la web.

Cada elemento incluirá un icono, un título y una descripción breve. Utiliza la rejilla de Bootstrap para presentarlos en tres columnas en pantallas medianas y superiores y en una columna en móviles.

Puedes utilizar [Bootstrap Icons](https://icons.getbootstrap.com/) o los recursos gráficos obtenidos en la práctica anterior.

![](media/EjercicioBootstrap_p2_xl.png) 

### Componentes adicionales  

Se valorará positivamente la incorporación de otros componentes cuando aporten una funcionalidad o mejora visual real:

- Alerts y Badges
- List groups
- Breadcrumbs
- Accordion
- Modales

## Entrega

Entrega el proyecto web completo en el repositorio con los archivos *HTML*, *CSS* y los recursos gráficos utilizados, junto con documentación básica en formato Markdown de la guía de estilo usada y algunas capturas de la web.

## Valoración y testing

Para la evaluación de la práctica se tendrá en cuenta:

- Uso correcto y variado de **componentes Bootstrap** obligatorios y adicionales valorables.
- Aplicación adecuada del **sistema de rejilla y diseño**.
- Coherencia estética y visual con la **temática elegida**
- Funcionamiento adecuado del **comportamiento responsive** para los diferentes tamaños de pantalla.
- Claridad y organización del código *HTML* y *CSS*.
- Inclusión de títulos o descripciones en las diapositivas o galerías avanzadas.
- Correcta implementación, variedad y funcionalidad de los campos del **formulario**.
- Inclusión de una **tabla de pruebas** donde se documenten:
  - Validaciones responsive.
  - Casos de validación del formulario.
  - Campos correctos e incorrectos.
  - Resultado esperado y resultado obtenido.
- **Documentación** de la web en formato *markdown* con capturas de la web y su funcionamiento.
