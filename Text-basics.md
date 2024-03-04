## Citas

Cuando incluyas lenguaje de marcado en un artículo o una entrada de blog, es recomendable que incluyas una cita o una cita inicial, con o sin una cita visible. Hay elementos para estos tres componentes: `<blockquote>`, `<q>` y `<cite>` para una cita visible, o el atributo `cite` para proporcionar más información para la búsqueda.

En HTML, hay elementos específicos para representar citas de texto. Estos elementos son útiles para estructurar y dar contexto a las citas dentro del contenido de una página web. Aquí están los elementos principales para manejar citas en HTML:

1. **`<blockquote>`**: Este elemento se utiliza para citas largas que se separan del texto principal, a menudo con un estilo diferente, como una sangría. Por lo general, se muestra como un bloque de texto independiente.

```html
<blockquote>
    <p>La verdadera felicidad consiste en hacer el bien sin esperar nada a cambio.</p>
    <footer>—Mahatma Gandhi</footer>
</blockquote>
```

2. **`<q>`**: Este elemento se utiliza para citas cortas que forman parte del flujo del texto principal. Por lo general, se muestra entre comillas.

```html
<p>Como dijo Albert Einstein, <q>La imaginación es más importante que el conocimiento</q>.</p>
```

3. **`<cite>`**: Este elemento se utiliza para indicar la fuente de una cita. Se coloca dentro del elemento `<blockquote>` o `<q>`.

```html
<blockquote>
    <p>La verdadera felicidad consiste en hacer el bien sin esperar nada a cambio.</p>
    <footer><cite>Mahatma Gandhi</cite></footer>
</blockquote>
```

Además de estos elementos, también puedes utilizar el atributo `cite` en `<blockquote>` y `<q>` para proporcionar un enlace a la fuente de la cita:

```html
<blockquote cite="https://es.wikipedia.org/wiki/Mahatma_Gandhi">
    <p>La verdadera felicidad consiste en hacer el bien sin esperar nada a cambio.</p>
    <footer><cite>Mahatma Gandhi</cite></footer>
</blockquote>
```

Recuerda que el uso de estos elementos no solo ayuda a estructurar mejor tu contenido, sino que también mejora la accesibilidad y la legibilidad de tu página web.