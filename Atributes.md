## Atributos

Los atributos en HTML son piezas de información adicionales que se adjuntan a los elementos HTML para proporcionar detalles específicos sobre ellos. Estos detalles pueden influir en la presentación, comportamiento o accesibilidad del elemento en el navegador web. Los atributos se definen dentro de las etiquetas de apertura de los elementos y generalmente siguen la sintaxis `nombre="valor"`. Aquí hay una explicación más detallada junto con ejemplos:

![atributos](https://i.postimg.cc/PrfmK8nf/attributes.png)
### Explicación:

Los atributos en HTML son clave para definir y dar contexto a los elementos en una página web. Proporcionan información adicional sobre un elemento, lo que puede ser crucial para el comportamiento y la presentación correctas en el navegador, así como para la accesibilidad del contenido. Los atributos pueden variar en función del tipo de elemento al que se aplican y pueden afectar desde la apariencia visual hasta la forma en que los elementos interactúan con los usuarios y las tecnologías de asistencia.

### Ejemplos:

1. **Atributos de presentación:**
   ```html
   <img src="imagen.jpg" alt="Descripción de la imagen">
   ```
   - `src`: Especifica la URL de la imagen que se va a mostrar.
   - `alt`: Proporciona un texto alternativo que se muestra si la imagen no se puede cargar o para mejorar la accesibilidad.

2. **Atributos de enlace:**
   ```html
   <a href="https://actecnology.com" title="Ir a AC Tecnology">Enlace a ACT</a>
   ```
   - `href`: Especifica la URL a la que se dirigirá el enlace.
   - `title`: Proporciona un texto que se muestra cuando el usuario coloca el cursor sobre el enlace.

3. **Atributos de formulario:**
   ```html
   <input type="text" id="nombre" name="nombre">
   ```
   - `type`: Define el tipo de entrada que se utilizará (en este caso, texto).
   - `id` y `name`: Identifican y nombran el campo de entrada, respectivamente.

4. **Atributos de estructura:**
   ```html
   <header role="banner">
       <h1>Encabezado de la página</h1>
   </header>
   ```
   - `role`: Define el papel o función del elemento (en este caso, indica que es un encabezado).

5. **Atributos de estilo y comportamiento:**
   ```html
   <button type="submit" onclick="enviarFormulario()">Enviar</button>
   ```
   - `type`: Define el tipo de botón (en este caso, un botón de envío).
   - `onclick`: Ejecuta una función de JavaScript cuando se hace clic en el botón.

Los ejemplos anteriores muestran algunos de los atributos comunes utilizados en HTML, pero hay muchos más que se pueden utilizar según las necesidades específicas de cada elemento y de la página web en general. Los atributos juegan un papel fundamental en la construcción de páginas web bien estructuradas y accesibles.

### Atributos booleanos

Si hay un atributo booleano, siempre es verdadero. Los atributos booleanos incluyen `autofocus`, `inert`, `checked`, `disabled`, `required`, `reversed`, `allowfullscreen`, `default`, `loop`, `autoplay`, `controls`, `muted`, `readonly`, `multiple`, y `selected`. Si uno (o más) de estos atributos está presente, el elemento está inhabilitado, obligatorio, solo lectura, etc. Si no está presente, no lo está.

Los valores booleanos se pueden omitir, establecer como una string vacía o ser el nombre del atributo, pero no es necesario que el valor se configure realmente en la string `true`. Todos los valores, incluidos `true`, `false` y 😀, aunque no sean válidos, se resolverán como verdaderos.

Estas tres etiquetas son equivalentes:
```html
<input required>
<input required="">
<input required="required">
```

### Atributos globales

Los atributos globales son atributos que se pueden configurar en cualquier elemento HTML, incluidos los elementos de `<head>`. Hay más de [30 atributos globales](https://developer.mozilla.org/docs/Web/HTML/Global_attributes#list_of_global_attributes). Si bien, en teoría, todos estos se pueden agregar a cualquier elemento HTML, algunos atributos globales no tienen efecto cuando se configuran en algunos elementos; por ejemplo, configurar `hidden` en una `<meta>` porque no se muestra el metacontenido. 

Algunos atributos globales: `id`, `class`.

### Atributos personalizados


Es posible que necesites un atributo que no esté en la especificación. HTML tiene lo que necesitas.
Puedes crear el atributo personalizado que quieras agregando el prefijo [data-](https://developer.mozilla.org/docs/Web/HTML/Global_attributes/data-*). Puedes asignar cualquier nombre al atributo que comience con data- seguido de cualquier serie de caracteres en minúscula que no comience con xml y no contengan dos puntos (:).