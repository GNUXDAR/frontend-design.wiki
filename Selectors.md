### Las partes de una regla CSS

Para comprender cómo funcionan los selectores y su función en CSS, es importante conocer las partes de una regla de CSS. Una regla de CSS es un bloque de código que contiene uno o más selectores y una o más declaraciones.

![css rules](https://i.postimg.cc/1tjVBq44/css-rules.png)

En esta regla de CSS, el selector es .my-css-rule, que busca todos los elementos con una clase de my-css-rule en la página. Hay tres declaraciones entre llaves. Una declaración es un par de propiedad y valor que aplica estilos a los elementos que coinciden con los selectores. Una regla CSS puede tener tantas declaraciones y selectores como desees.


## Selectores

Los selectores en CSS son patrones que se utilizan para seleccionar y aplicar estilos a elementos HTML específicos en una página web. Los selectores permiten a los desarrolladores apuntar y modificar de manera selectiva el estilo de uno o más elementos basados en su tipo, clase, identificador, estado o relación con otros elementos.

Aquí hay algunos tipos comunes de selectores en CSS:

1. **Selector de Tipo**: Selecciona todos los elementos de un tipo específico. Por ejemplo, `p` seleccionará todos los párrafos en la página.

```css
p {
    color: blue;
}
```

2. **Selector de Clase**: Selecciona todos los elementos que tienen una clase específica. Se utiliza el prefijo `.` seguido del nombre de la clase. Por ejemplo, `.destacado` seleccionará todos los elementos con la clase "destacado".

```css
.destacado {
    font-weight: bold;
}
```

3. **Selector de ID**: Selecciona un elemento con un identificador específico. Se utiliza el prefijo `#` seguido del nombre del identificador. Por ejemplo, `#encabezado` seleccionará el elemento con el ID "encabezado".

```css
#encabezado {
    font-size: 24px;
}
```

4. **Selector Universal**: Selecciona todos los elementos en la página. Se utiliza el asterisco (`*`). Por ejemplo, `*` seleccionará todos los elementos en la página.

```css
* {
    margin: 0;
    padding: 0;
}
```

5. **Selector de Atributo**: Selecciona elementos basados en sus atributos. Por ejemplo, `[type="button"]` seleccionará todos los elementos `<button>` que tienen el atributo `type` establecido en "button".

```css
input[type="button"] {
    background-color: gray;
}
```

6. **Selector de Descendencia**: Selecciona elementos que son descendientes directos de otro elemento. Se utiliza un espacio para separar los selectores. Por ejemplo, `div p` seleccionará todos los párrafos que son descendientes directos de un elemento `<div>`.

```css
div p {
    color: red;
}
```

Estos son solo algunos ejemplos de los muchos selectores disponibles en CSS. Los selectores son una parte fundamental de CSS y son utilizados extensamente para aplicar estilos de manera selectiva en páginas web.

Si tienes texto que solo deseas que sea más grande y rojo si se encuentra en el primer párrafo de un artículo, ¿cómo lo haces?

```html
<article>
  <p>I want to be red and larger than the other text.</p>
  <p>I want to be normal sized and the default color.</p>
</article>
```
Puedes usar un selector CSS para encontrar ese elemento específico y aplicar una regla de CSS como la siguiente.

```css
article p:first-of-type {
  color: red;
  font-size: 1.5em;
}
```

![paraphe](https://i.postimg.cc/Dz6zjTWD/Selectores-web-dev.png)

### Partes de una regla CSS

Una regla CSS consta de dos partes principales: el selector y el bloque de declaración. Aquí está la estructura general de una regla CSS:

```css
selector {
    propiedad: valor;
    /* Otras propiedades y valores */
}
```

1. **Selector**: El selector es el primer componente de una regla CSS y se utiliza para seleccionar uno o varios elementos HTML a los que se aplicarán los estilos. Puede ser un elemento HTML específico, una clase, un ID, un atributo, o cualquier combinación de estos.

    Ejemplos de selectores:
    - `h1`: Selecciona todos los elementos `<h1>`.
    - `.clase`: Selecciona todos los elementos que tienen la clase "clase".
    - `#id`: Selecciona el elemento con el ID "id".
    - `a:hover`: Selecciona los elementos `<a>` cuando están en estado de hover.

2. **Bloque de Declaración**: El bloque de declaración está contenido entre llaves `{}` y contiene una o más declaraciones CSS. Cada declaración CSS consiste en una propiedad y un valor separados por dos puntos `:` y terminados por un punto y coma `;`.

    Ejemplos de declaraciones:
    - `color: red;`: Define el color del texto como rojo.
    - `font-size: 16px;`: Define el tamaño de la fuente como 16 píxeles.
    - `background-color: #ffffff;`: Define el color de fondo como blanco.

    Es importante tener en cuenta que un bloque de declaración puede contener una o más declaraciones CSS separadas por punto y coma. Las propiedades y valores dentro del bloque de declaración determinan cómo se verán y se comportarán los elementos seleccionados por el selector.

Por ejemplo:

```css
h1 {
    color: blue;
    font-size: 24px;
}

.clase {
    background-color: yellow;
    border: 1px solid black;
}
```

En este ejemplo, la primera regla CSS selecciona todos los elementos `<h1>` y establece el color del texto en azul y el tamaño de la fuente en 24 píxeles. La segunda regla CSS selecciona todos los elementos que tienen la clase "clase" y establece el color de fondo en amarillo y un borde negro de 1 píxel.

### pseudoclases y pdeudoelementos

Las pseudoclases y pseudo-elementos en CSS son selectores adicionales que te permiten aplicar estilos a elementos HTML en ciertas condiciones o partes específicas de un elemento.

### Pseudoclases:

Las pseudoclases se utilizan para definir el estado especial de un elemento HTML. Por ejemplo, puedes aplicar estilos a un enlace solo cuando el usuario pasa el ratón sobre él (`:hover`) o cuando está activo (`:active`).

Algunas pseudoclases comunes incluyen:

- `:hover`: Se aplica cuando el usuario pasa el ratón sobre el elemento.
- `:active`: Se aplica cuando el usuario hace clic en el elemento.
- `:focus`: Se aplica cuando el elemento tiene el foco de entrada.
- `:first-child`: Se aplica al primer hijo de un elemento.
- `:last-child`: Se aplica al último hijo de un elemento.
- `:nth-child()`: Se aplica a los elementos que coinciden con una fórmula específica.

Ejemplo de uso de pseudoclases:

```css
a:hover {
    color: red;
}

input:focus {
    border: 2px solid blue;
}
```

### Pseudo-elementos:

Los pseudo-elementos se utilizan para seleccionar y estilizar partes específicas de un elemento HTML. Por ejemplo, puedes aplicar estilos al primer carácter (`::first-letter`) o al primer línea (`::first-line`) de un párrafo.

Algunos pseudo-elementos comunes incluyen:

- `::before`: Permite insertar contenido antes del contenido del elemento seleccionado.
- `::after`: Permite insertar contenido después del contenido del elemento seleccionado.
- `::first-letter`: Selecciona la primera letra de un elemento.
- `::first-line`: Selecciona la primera línea de texto de un elemento.
- `::selection`: Selecciona el texto seleccionado por el usuario.

Ejemplo de uso de pseudo-elementos:

```css
p::first-letter {
    font-size: 200%;
}

p::first-line {
    font-weight: bold;
}
```

Estos son solo algunos ejemplos de cómo puedes usar pseudoclases y pseudo-elementos para aplicar estilos de manera selectiva en tu página web. Son herramientas poderosas que te permiten crear diseños y efectos visuales sofisticados.

### Combinadores

Los combinadores en CSS son parte de los selectores avanzados que te permiten seleccionar elementos basados en su relación con otros elementos en el árbol de documentos HTML. Los combinadores se utilizan para combinar varios selectores y definir reglas de estilo más específicas.

Aquí hay algunos combinadores comunes en CSS:

1. **Combinador de Descendencia (Espacio)**: Selecciona un elemento que es descendiente directo de otro elemento.

   ```css
   div p {
       /* Estilos aplicados a los elementos <p> que son descendientes directos de <div> */
   }
   ```

2. **Combinador de Hijos (>)**: Selecciona un elemento que es un hijo directo de otro elemento.

   ```css
   div > p {
       /* Estilos aplicados a los elementos <p> que son hijos directos de <div> */
   }
   ```

3. **Combinador de Adyacente (+)**: Selecciona un elemento que es adyacente inmediato a otro elemento.

   ```css
   h2 + p {
       /* Estilos aplicados al primer elemento <p> que es adyacente inmediato a un elemento <h2> */
   }
   ```

4. **Combinador de Hermanos (~)**: Selecciona todos los elementos hermanos que siguen a un elemento específico.

   ```css
   h2 ~ p {
       /* Estilos aplicados a todos los elementos <p> que son hermanos de un elemento <h2> */
   }
   ```

5. **Combinador de Grupo (,)**: Permite agrupar múltiples selectores en una sola regla.

   ```css
   h1, h2, h3 {
       /* Estilos aplicados a todos los elementos <h1>, <h2> y <h3> */
   }
   ```

Estos combinadores te permiten seleccionar y aplicar estilos a elementos HTML de manera más precisa y específica, lo que puede ser útil para crear diseños más complejos y elaborados en tus páginas web. Es importante comprender cómo funcionan estos combinadores y cómo se pueden utilizar de manera efectiva en tu código CSS.

### Selectores compuestos

Los selectores compuestos en CSS te permiten combinar múltiples selectores en una sola regla de estilo. Esto significa que puedes aplicar estilos a elementos que cumplan con ciertas condiciones o que tengan múltiples características.

Los selectores compuestos se crean al combinar diferentes tipos de selectores, como selectores de tipo, selectores de clase, selectores de ID, etc. Puedes combinar estos selectores utilizando espacios, comas u otros combinadores para formar un selector compuesto.

Aquí tienes algunos ejemplos de selectores compuestos:

1. **Selector de Clase y Selector de Tipo**:

   ```css
   .destacado p {
       /* Estilos aplicados a todos los elementos <p> que son descendientes de un elemento con la clase "destacado". */
   }
   ```

2. **Selector de Clase y Selector de ID**:

   ```css
   #encabezado .logo {
       /* Estilos aplicados a todos los elementos con la clase "logo" que son descendientes de un elemento con el ID "encabezado" */
   }
   ```

3. **Selector de Clase y Pseudoclase**:

   ```css
   .enlace:hover {
       /* Estilos aplicados a todos los elementos con la clase "enlace" cuando están en estado de hover */
   }
   ```

4. **Selector de Atributo y Selector de Pseudo-elemento**:

   ```css
   a[href^="http"]::after {
       /* Estilos aplicados a los pseudo-elementos ::after de todos los enlaces que tienen un atributo href que comienza con "http" */
   }
   ```

5. **Selector Universal y Selector de Descendencia**:

   ```css
   body div {
       /* Estilos aplicados a todos los elementos <div> que son descendientes de <body> */
   }
   ```

Usar selectores compuestos te permite apuntar con precisión a los elementos que deseas estilizar en tu página web, lo que facilita la aplicación de estilos específicos y coherentes en toda tu página. Es importante entender cómo funcionan los diferentes tipos de selectores y cómo pueden combinarse para lograr el resultado deseado en tus estilos CSS.