## HTML Semántico

Con más de 100 elementos HTML y la capacidad de crear elementos personalizados, hay infinitas maneras de marcar tu contenido; sin embargo, algunas formas, en particular semántica, son mejores que otras.

Semántico significa "relacionado con el significado". Escribir código HTML semántico significa usar elementos HTML para estructurar el contenido en función del significado de cada elemento, no de su apariencia.

HTML semántico se refiere a utilizar elementos HTML de manera significativa y descriptiva para transmitir la estructura y el significado del contenido de una página web, en lugar de simplemente utilizar elementos con fines de presentación visual. El HTML semántico ayuda a mejorar la accesibilidad, la indexación por parte de los motores de búsqueda y la comprensión del contenido por parte de los desarrolladores y otros lectores de la página.

Aquí hay algunos principios y ejemplos de HTML semántico:

1. **Uso de elementos estructurales significativos:** En lugar de usar solo `<div>` y `<span>` para envolver contenido, se deben utilizar elementos semánticos como `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>`, etc., para representar la estructura y los componentes de la página web de manera más clara.

```html
<header>
    <h1>Encabezado de la página</h1>
    <nav>
        <ul>
            <li><a href="#">Inicio</a></li>
            <li><a href="#">Acerca de</a></li>
            <li><a href="#">Contacto</a></li>
        </ul>
    </nav>
</header>

<main>
    <article>
        <h2>Título del artículo</h2>
        <p>Contenido del artículo...</p>
    </article>
    <section>
        <h2>Sección de servicios</h2>
        <p>Descripción de los servicios...</p>
    </section>
</main>

<footer>
    <p>Derechos de autor © 2024 Mi Empresa</p>
</footer>
```

2. **Proporcionar una estructura lógica:** Utiliza los elementos HTML de manera que reflejen la jerarquía y relación entre diferentes partes del contenido. Por ejemplo, el elemento `<nav>` se utiliza para agrupar enlaces de navegación, el elemento `<article>` se utiliza para un contenido independiente, etc.

3. **Uso de elementos de encabezado correctamente:** Utiliza los elementos de encabezado `<h1>` a `<h6>` de manera adecuada para estructurar la jerarquía de encabezados en la página, donde `<h1>` representa el encabezado principal y los niveles descendentes representan subsecciones.

4. **Proporcionar alternativas de texto para contenido no textual:** Utiliza atributos como `alt` en elementos de imagen (`<img>`) y `aria-label` en elementos que requieren etiquetas adicionales para mejorar la accesibilidad y la comprensión del contenido.

El uso adecuado de HTML semántico no solo mejora la experiencia de los usuarios y la accesibilidad del sitio web, sino que también proporciona un mejor contexto para los motores de búsqueda, lo que puede mejorar el posicionamiento en los resultados de búsqueda.


## Atributo role
El atributo `role` en HTML se utiliza para proporcionar información adicional sobre la función de un elemento en una página web. Este atributo es especialmente importante para mejorar la accesibilidad de los sitios web, ya que permite a los lectores de pantalla y otros dispositivos de asistencia comprender mejor la estructura y el propósito de los elementos en la página.

El valor del atributo `role` especifica el papel o función que desempeña el elemento en la página. Algunos valores comunes de `role` incluyen:

1. **`role="navigation"` (navegación):** Indica que el elemento es una sección de navegación, como un menú de navegación.

2. **`role="main"` (principal):** Indica que el elemento contiene el contenido principal de la página.

3. **`role="banner"` (encabezado):** Indica que el elemento es el encabezado de la página.

4. **`role="contentinfo"` (información de contenido):** Indica que el elemento proporciona información sobre el contenido, como el pie de página de la página.

5. **`role="article"` (artículo):** Indica que el elemento representa un contenido independiente y autónomo, como un artículo o una publicación de blog.

6. **`role="button"` (botón):** Indica que el elemento es un botón interactivo.

7. **`role="link"` (enlace):** Indica que el elemento es un enlace a otra página o recurso.

8. **`role="alert"` (alerta):** Indica que el elemento proporciona un mensaje importante que requiere la atención del usuario.

Por ejemplo, aquí hay cómo se podría utilizar el atributo `role` en un menú de navegación:

```html
<nav role="navigation">
    <ul>
        <li><a href="/">Inicio</a></li>
        <li><a href="/productos">Productos</a></li>
        <li><a href="/servicios">Servicios</a></li>
        <li><a href="/contacto">Contacto</a></li>
    </ul>
</nav>
```

Es importante recordar que, aunque el atributo `role` es útil para mejorar la accesibilidad, no debe usarse como un reemplazo para el uso adecuado de los elementos semánticos de HTML. Siempre es preferible utilizar los elementos HTML semánticos adecuados cuando sea posible, y solo utilizar el atributo `role` cuando sea necesario para mejorar la accesibilidad.