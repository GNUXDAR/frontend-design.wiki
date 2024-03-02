# Descripción General
Estas lineas en la que espero que me puedas acompañar es un viaja hacia el fantástico
mundo del desarrollo web al que te invito sigas con muchas ganas y emoción, si haces lo que sea
que hagas, con energías y ganas las disfrutaras mucho mas así que acompáñame a esta aventura de
código.
Esto va dirigido tanto para principiantes como para expertos, quien sabe y llenes algunos
huecos de conocimientos sobre HTML.
Prometo que no se dañó ninguna maquina durante la creación de este material ;)

## Elemento
En HTML (HyperText Markup Language), los elementos son los bloques de construcción fundamentales que componen una página web. Cada elemento está delimitado por etiquetas, que pueden ser etiquetas de apertura `<tag>` y etiquetas de cierre `</tag>`, o en algunos casos, etiquetas auto-cerradas `<tag />`. 

Un elemento HTML puede consistir en texto, otros elementos anidados, atributos y comentarios. Los elementos pueden representar desde el contenido textual simple hasta elementos más complejos como imágenes, formularios, listas, tablas, entre otros.

Por ejemplo, en HTML básico, el elemento de encabezado se define utilizando la etiqueta `<h1>` para el encabezado principal, `<h2>` para un encabezado de segundo nivel, y así sucesivamente hasta `<h6>` para el encabezado de sexto nivel. Un ejemplo de uso sería:

```html
<h1>Este es un encabezado de primer nivel</h1>
```

Aquí, `<h1>` es el elemento de encabezado de primer nivel que envuelve el texto "Este es un encabezado de primer nivel".

![elemento](https://i.postimg.cc/MHQX3dTj/the-tags-content-make-10a59ba9efd26-856.png)

### Elementos no reemplazados
Los elementos que no se reemplazan tienen etiquetas de apertura y de cierre (a veces opcionales) que los encierran y pueden incluir texto y otras etiquetas como sub-elementos. Estas etiquetas de encerrar pueden convertir una frase o imagen en un hipervínculo, pueden convertir una oración en un encabezado, pueden dar énfasis a las palabras, etc.

Los elementos no reemplazados en HTML son aquellos cuyo contenido es definido directamente dentro del código HTML y no está determinado por un recurso externo. Estos elementos permiten mostrar texto, otros elementos HTML, o incluso contenido generado dinámicamente. Algunos ejemplos de elementos no reemplazados comunes incluyen:

1. **Elementos de texto:** Como párrafos (`<p>`), encabezados (`<h1>`, `<h2>`, etc.), listas (`<ul>`, `<ol>`, `<dl>`), y elementos de texto en línea (`<span>`, `<strong>`, `<em>`, etc.).

```html
<p>Este es un párrafo de texto.</p>
<h2>Este es un encabezado de segundo nivel</h2>
<ul>
  <li>Elemento de lista 1</li>
  <li>Elemento de lista 2</li>
</ul>
```

2. **Elementos de estructura:** Como divisiones (`<div>`) y secciones (`<section>`, `<article>`, `<aside>`, etc.). Estos elementos se utilizan para organizar y estructurar el contenido de una página web.

```html
<div>
  <p>Este es un contenido dentro de un div.</p>
</div>

<section>
  <h3>Sección de noticias</h3>
  <article>
    <h4>Título de la noticia 1</h4>
    <p>Contenido de la noticia 1</p>
  </article>
</section>
```

Estos elementos no reemplazados permiten una mayor flexibilidad en la presentación y estructura del contenido de una página web, ya que el contenido es directamente manipulable a través de HTML y CSS.

### Elementos reemplazados
Los elementos reemplazados son los elementos reemplazados por objetos, un widget de IU en el caso de la mayoia de los controles de formularions, y aquellos cuyo contenido y aspecto son proporcionados por un recurso externo, como una imagen, vídeo, audio, entre otros. A diferencia de los elementos no reemplazados, su contenido no es directamente manipulable mediante HTML y CSS, sino que se sustituye completamente por el contenido del recurso externo. Algunos ejemplos comunes de elementos reemplazados son:

1. **`<img>` (Imagen):** Este elemento se utiliza para incrustar imágenes en una página web. El contenido del elemento es la propia imagen especificada en el atributo `src`.

   ```html
   <img src="imagen.jpg" alt="Descripción de la imagen">
   ```

2. **`<audio>` y `<video>` (Audio y Vídeo):** Estos elementos se utilizan para incrustar contenido multimedia de audio y vídeo en una página web. El contenido del elemento es el archivo multimedia especificado en el atributo `src`.

   ```html
   <audio src="audio.mp3" controls>
     Tu navegador no soporta el elemento de audio.
   </audio>

   <video src="video.mp4" controls>
     Tu navegador no soporta el elemento de vídeo.
   </video>
   ```

3. **`<object>` (Objeto):** El elemento HTML <object> representa un recurso externo, que puede ser tratado como una imagen, un contexto de navegación anidado, o como un recurso que debe ser manejado por un plugin.

Este elemento se utiliza para incrustar varios tipos de contenido, como Flash, PDF, etc. El contenido del objeto es el recurso especificado mediante el atributo `data` o `src`.

   ```html
   <object data="documento.pdf" type="application/pdf" width="300" height="200">
     Tu navegador no soporta archivos PDF. Puedes descargarlo <a href="documento.pdf">aquí</a>.
   </object>
   ```

4. **Elementos de formulario especiales:** Algunos elementos de formulario como `input` con `type="image"` también se consideran elementos reemplazados.

Estos elementos tienen un comportamiento particular en términos de estilo y manipulación, y a menudo permiten la interacción del usuario con ellos, ya sea a través de controles de reproducción para contenido multimedia o mediante la entrada de datos en formularios.

### Atributos
Los atributos en HTML proporcionan información adicional sobre un elemento y pueden influir en su comportamiento o apariencia. Los atributos se especifican dentro de la etiqueta de apertura de un elemento y tienen la forma de un par de nombre y valor. Algunos atributos son específicos de ciertos elementos, mientras que otros son comunes y pueden aplicarse a varios elementos. Aquí hay algunos ejemplos de atributos comunes en HTML:

1. **`id`:** Identifica de forma única un elemento dentro del documento. No debe haber más de un elemento con el mismo `id` en el mismo documento.

   ```html
   <div id="miDiv">Contenido del div</div>
   ```

2. **`class`:** Asigna una o más clases al elemento, lo que permite aplicar estilos CSS o seleccionar elementos mediante JavaScript.

   ```html
   <p class="destacado">Texto destacado</p>
   ```

3. **`src`:** Especifica la URL del recurso que se va a incrustar, como una imagen, audio, vídeo, etc.

   ```html
   <img src="imagen.jpg" alt="Descripción de la imagen">
   ```

4. **`href`:** Especifica la URL a la que debe dirigirse un enlace.

   ```html
   <a href="https://www.ejemplo.com">Enlace a Ejemplo</a>
   ```

5. **`alt`:** Proporciona un texto alternativo para elementos como imágenes, que se muestra cuando el recurso no se puede cargar o para mejorar la accesibilidad.

   ```html
   <img src="imagen.jpg" alt="Descripción de la imagen">
   ```

6. **`title`:** Proporciona un texto que se muestra cuando el usuario coloca el cursor sobre el elemento.

   ```html
   <a href="https://arturocabrera.com" title="Ir a mi web">Enlace a mi web personal</a> 
    ```
ó  
   ```html
   <a href="https://actecnology.com" title="Ir a web de AC Tecnology">Enlace a mi web de negocios</a>
   ```

Estos son solo algunos ejemplos de atributos comunes en HTML. Existen muchos otros atributos que pueden aplicarse a diferentes elementos y que proporcionan funcionalidades específicas.