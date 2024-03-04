## Imagenes

Para mostrar imágenes en HTML, se utiliza el elemento `<img>`. Este elemento es uno de los más simples en HTML, pero es fundamental para la presentación visual de una página web. Aquí tienes una descripción detallada de cómo usar el elemento `<img>` y algunos de sus atributos comunes:

### Estructura básica:

El elemento `<img>` no tiene una etiqueta de cierre, ya que es un elemento vacío que solo contiene atributos. Aquí hay un ejemplo básico de cómo se ve la estructura de una etiqueta `<img>`:

```html
<img src="ruta/de/la/imagen.jpg" alt="Descripción de la imagen">
```

### Atributos comunes:

1. **`src`**: Especifica la ruta de la imagen que se va a mostrar. Puede ser una URL absoluta o relativa al directorio de la página web.

2. **`alt`**: Proporciona un texto alternativo que se mostrará si la imagen no se puede cargar correctamente. Además, es importante para la accesibilidad y para los motores de búsqueda.

3. **`width` y `height`**: Estos atributos especifican el ancho y la altura de la imagen, respectivamente, en píxeles. Se pueden utilizar para cambiar el tamaño de la imagen en la página.

4. **`title`**: Proporciona un texto de información sobre herramientas que se muestra cuando el usuario pasa el cursor sobre la imagen.

5. **`loading`**: Este atributo especifica cómo se debe cargar la imagen. Los valores posibles son `auto`, `eager` y `lazy`, donde `auto` es el valor predeterminado, `eager` indica que la imagen debe cargarse inmediatamente y `lazy` indica que la imagen debe cargarse solo cuando esté cerca del área visible de la página.

### Ejemplo completo:

Aquí tienes un ejemplo completo que muestra cómo se utiliza el elemento `<img>` con algunos de sus atributos:

```html
<img src="imagen.jpg" alt="Gato jugando con una bola de lana" width="300" height="200" title="Gato jugando">
```

En este ejemplo, la imagen "imagen.jpg" se mostrará en la página con un ancho de 300 píxeles y una altura de 200 píxeles. Si la imagen no se puede cargar, se mostrará el texto alternativo "Gato jugando con una bola de lana". Cuando el usuario pase el cursor sobre la imagen, se mostrará un texto de información sobre herramientas que dice "Gato jugando".

Es importante recordar que las imágenes son una parte importante de la presentación visual de una página web y que se deben utilizar de manera efectiva para mejorar la experiencia del usuario. Además, es esencial optimizar las imágenes para web para garantizar tiempos de carga rápidos.