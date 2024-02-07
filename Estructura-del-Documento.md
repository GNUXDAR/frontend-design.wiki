Los documentos HTML incluyen una declaración de tipo de documento y el elemento raíz <html>. En el elemento <html>, se anidan el encabezado y el cuerpo del documento. Si bien el visitante vidente no puede ver el encabezado del documento, es fundamental que el sitio funcione correctamente. Contiene toda la metainformación, incluida la información para los motores de búsqueda y los resultados de las redes sociales, los íconos de la pestaña del navegador y el acceso directo en la pantalla principal del dispositivo móvil, y el comportamiento y la presentación de tu contenido. En esta sección, descubrirás los componentes que, aunque no están visibles, están presentes en casi todas las páginas web.

Para crear un sitio primero incluye los componentes que deben considerarse esenciales para cada página web: el tipo de documento, el lenguaje humano del contenido, el grupo de caracteres y, por supuesto, el título o nombre del sitio o la aplicación.


## Agregar a cada documento HTML

Hay varias funciones que deben considerarse esenciales para todas y cada una de las páginas web. Si faltan estos elementos, los navegadores procesarán el contenido, pero los incluirán. siempre.


### `<!DOCTYPE html>`
Lo primero en cualquier documento HTML es el preámbulo. Para HTML, todo lo que necesitas es <!DOCTYPE html>. Puede parecer un elemento HTML, pero no lo es. Es un tipo especial de nodo llamado "doctype". El doctype le indica al navegador que use el modo estándar. Si se omite, los navegadores usarán un modo de renderización diferente conocido como [modo no estándar](https://developer.mozilla.org/docs/Web/HTML/Quirks_Mode_and_Standards_Mode). Incluir el doctype ayuda a evitar el modo no estándar.



### `<html>`
<html> es el elemento raíz de un documento HTML. Es el elemento superior de <head> y <body>, y contiene todo el contenido del documento HTML, excepto doctype. Si se omite, será implícito, pero es importante incluirlo, ya que este es el elemento en el que se declara el idioma del contenido del documento.  



### Idioma del contenido
El atributo de idioma lang que se agrega a la etiqueta <html> define el idioma principal del documento. El valor del [atributo lang](https://developer.mozilla.org/docs/Web/HTML/Global_attributes/lang#language_tag_syntax) es un código de idioma ISO de dos o tres letras seguido de la región. Esta región es opcional, pero se recomienda usarla, ya que un idioma puede variar mucho según la región. Por ejemplo, el francés es muy diferente en Canadá (fr-CA) y Burkina Faso (fr-BF). Esta declaración de idioma permite que los lectores de pantalla, los motores de búsqueda y los servicios de traducción conozcan el idioma del documento.

El atributo lang no se limita a la etiqueta <html>. Si hay texto en la página que está en un idioma diferente del idioma principal del documento, se debe usar el atributo lang para identificar excepciones al idioma principal del documento. Al igual que cuando se incluye en la cabeza, el atributo lang del cuerpo no tiene efecto visual. Solo agrega semántica, lo que permite que las tecnologías de accesibilidad y los servicios automatizados conozcan el idioma del contenido afectado.

Además de configurar el idioma del documento y las excepciones a ese idioma base, el atributo se puede usar en selectores CSS. <span lang="fr-fr">Ceci n'est pas une pipe.</span> se puede orientar con el atributo y los selectores de idioma [[lang|="fr"]](https://developer.mozilla.org/docs/Web/CSS/Attribute_selectors#attrvalue_3) y [:lang(fr)](https://developer.mozilla.org/docs/Web/CSS/:lang).

### <head>
Anidados entre las etiquetas <html> de apertura y cierre, encontramos los dos elementos secundarios: <head> y <body>:
`<!DOCTYPE html>
<html lang="en-US">
  <head>
  </head>
  <body>
  </body>
</html>`

El <head>, o encabezado de metadatos del documento, contiene todos los metadatos de un sitio o una aplicación. El cuerpo incluye el contenido visible. El resto de esta sección se enfoca en los componentes que se encuentran anidados dentro del <head></head> de apertura y cierre.

### Componentes obligatorios dentro de `<head>`
Los metadatos del documento, incluidos el título del documento, el conjunto de caracteres, la configuración del viewport, la descripción, la URL base, los vínculos de la hoja de estilo y los íconos, se encuentran en el elemento <head>. Aunque es posible que no necesites todas estas funciones, siempre incluye la configuración de grupo de caracteres, título y viewport.

### Codificación de caracteres
El primer elemento de <head> debe ser la declaración de codificación de caracteres charset. Se incluye antes del título para garantizar que el navegador pueda renderizar los caracteres de ese título y todos los caracteres del resto del documento.

La [codificación predeterminada](https://html.spec.whatwg.org/multipage/parsing.html#documentEncoding) de la mayoría de los navegadores es windows-1252, según la configuración regional. Sin embargo, debes usar [UTF-8](https://developer.mozilla.org/docs/Glossary/UTF-8), ya que habilita la codificación de uno a cuatro bytes de todos los caracteres, incluso de los que ni siquiera sabías que existían. Además, es el tipo de codificación requerido por HTML5.

Incluye lo siguiente para establecer la codificación de caracteres en UTF-8:

`<meta charset="utf-8" />`

Si declaras UTF-8 (no distingue mayúsculas de minúsculas), incluso puedes incluir emojis en el título (pero no lo hagas).

La codificación de caracteres se hereda en todo el documento, incluso en `<style>` y `<script>`. Esta pequeña declaración significa que puedes incluir emojis en los nombres de clase y en selectorAPI (de nuevo, no lo hagas). Si [usas emojis](https://readabilityguidelines.co.uk/images/emojis/), asegúrate de usarlos de una manera que mejore la usabilidad sin afectar la accesibilidad.

### Título del documento
Tu página principal y todas las páginas adicionales deben tener un título único. El contenido del título del documento, el texto entre las etiquetas `<title>` de apertura y cierre, se muestra en la pestaña del navegador, la lista de ventanas abiertas, el historial, los resultados de la búsqueda y, a menos que se definan mejor mediante [etiquetas `<meta>`](https://web.dev/learn/html/metadata?authuser=1&hl=es-419), en las tarjetas de las redes sociales.

`<title>Machine Learning Workshop</title>`

### Metadatos de viewport
La otra metaetiqueta que debe considerarse esencial es la metaetiqueta [viewport](https://web.dev/learn/design/intro?authuser=1&hl=es-419#a_meta_element_for_viewport), que ayuda a la capacidad de respuesta del sitio y permite que el contenido se renderice bien de forma predeterminada, independientemente del ancho del viewport. Si bien la [metaetiqueta de viewport](https://developer.mozilla.org/docs/Web/HTML/Viewport_meta_tag) está disponible desde junio de 2007, cuando se lanzó el primer iPhone, recientemente se [documentó en una especificación](https://drafts.csswg.org/css-viewport/#viewport-meta). Sin dudas se recomienda, ya que permite controlar el tamaño y la escala de un viewport, y evita que se reduzca el tamaño del contenido del sitio para adaptarlo a un sitio de 960 px en una pantalla de 320 px.

`<meta name="viewport" content="width=device-width" />`

El código anterior significa "hacer que el sitio sea responsivo, comenzando por hacer que el ancho del contenido sea el ancho de la pantalla". Además de `width`, puedes configurar el zoom y la escalabilidad, pero ambos establecen valores accesibles de forma predeterminada. Si quieres ser explícito, incluye lo siguiente:

`<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=1" />`

El viewport forma parte de la [auditoría de accesibilidad de Lighthouse](https://web.dev/meta-viewport?authuser=1&hl=es-419); tu sitio se aprobará si es escalable y no tiene un tamaño máximo establecido.

Hasta ahora, el esquema de nuestro archivo HTML es el siguiente:

`<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Machine Learning Workshop</title>
    <meta name="viewport" content="width=device-width" />
  </head>
  <body>

  </body>
</html>`


### Otro contenido de <head>
Hay mucho más en `<head>`. Todos los metadatos, de hecho. La mayoría de los elementos que encontrarás en `<head>` se abordan aquí, y se guardan una gran cantidad de opciones de `<meta>` para el siguiente capítulo.

Ya viste el conjunto de caracteres meta y el título del documento, pero hay muchos más metadatos fuera de las etiquetas `<meta>` que deberían incluirse.

### CSS
`<head>` es donde incluyes estilos para tu HTML. Existe una [ruta de aprendizaje dedicada a CSS](https://web.dev/learn/css?authuser=1&hl=es-419) si quieres aprender sobre estilos, pero debes saber cómo incluirlos en tus documentos HTML.

Existen tres formas de incluir CSS: `<link>`, `<style>` y el atributo `style`.

Las dos formas principales de incluir estilos en tu archivo HTML son incluir un recurso externo por medio de un elemento `<link>` con el atributo `rel` establecido en `stylesheet` o incluir CSS directamente en el encabezado del documento, dentro de las etiquetas `<style>` de apertura y cierre.

La etiqueta `<link>` es el método preferido para incluir hojas de estilo. Vincular una o varias hojas de estilo externas es bueno para la experiencia del desarrollador y el rendimiento del sitio: puedes mantener CSS en un solo lugar, en lugar de esparcirse por todas partes, y los navegadores pueden almacenar en caché el archivo externo, lo que significa que no es necesario volver a descargarlo con cada navegación de la página.

La sintaxis es `<link rel="stylesheet" href="styles.css">`, en la que estilos.css es la URL de tu hoja de estilo. A menudo, verás `type="text/css"`. No es necesario. Si incluyes estilos escritos en algo que no sea CSS, el type es necesario. Sin embargo, como no hay ningún otro tipo, este atributo tampoco es necesario. El atributo rel define la relación: en este caso, `stylesheet`. Si omites este paso, no se vinculará tu CSS.

En breve, descubrirás otros valores de `rel`, pero primero analicemos otras formas de incluir CSS.

Si deseas que los estilos de tu hoja de estilo externa se encuentren dentro de una capa en cascada, pero no tienes acceso para editar el archivo CSS con el fin de colocarle la información de la capa, debes incluir el CSS con [`@import`](https://developer.mozilla.org/docs/Web/CSS/@import) dentro de una `<style>`:

`<style>
  @import "styles.css" layer(firstLayer);
</style>`

Cuando utilices `@import` para importar hojas de estilo a tu documento (opcionalmente en capas en cascada), las sentencias `@import` deben ser las primeras sentencias en tu `<style>` o la hoja de estilo vinculada, fuera de la declaración del grupo de caracteres.

Si bien las capas de cascada aún son bastante nuevas, y es posible que no veas el `@import` en un `<style>` de encabezado, a menudo verás propiedades personalizadas declaradas en un bloque de estilo de encabezado:

`<style>
  :root {
    --theme-color: #226DAA;
  }
</style>`

> Nota: Los estilos, la capa de presentación, son el campo de acción de CSS. Aquí, estamos analizando cómo adjuntar tus estilos a la capa de contenido, tu HTML. Si te interesa el CSS del código anterior, busca las [capas de cascada](https://developer.mozilla.org/docs/Learn/CSS/Building_blocks/Cascade_layers) y las [propiedades personalizadas](https://developer.mozilla.org/docs/Web/CSS/Using_CSS_custom_properties).

