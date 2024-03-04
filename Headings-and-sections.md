## Encabezados y Secciones

Los encabezados y las secciones son dos conceptos importantes en HTML que se utilizan para estructurar y organizar el contenido de una página web de manera semántica y accesible.

### Estructura del documento

Este módulo comienza con `<header>` y `<footer>`, ya que son únicos, ya que solo a veces son elementos de referencia o de "secciones". Abordaremos el elemento de sección "tiempo completo" analizando los diseños de página más comunes:

![header](https://i.postimg.cc/15tf1szs/a-layout-a-header-three-31026f6b6c4b4-856.png)

Un diseño con un encabezado, dos barras laterales y un pie de página se conoce como el [diseño del Santo Grial](https://web.dev/patterns/layout/holy-grail?authuser=1&hl=es-419). Existen muchas formas de marcar este contenido, como las siguientes:

```html
<body>
  <header>Header</header>
  <nav>Nav</nav>
  <main>Content</main>
  <aside>Aside</aside>
  <footer>Footer</footer>
</body>
```
En el caso de un blog, el uso de articulos en main:

```html
<body>
  <header>Header</header>
  <nav>Nav</nav>
  <main>
    <article>First post</article>
    <article>Second post</article>
  </main>
  <aside>Aside</aside>
  <footer>Footer</footer>
</body>
```

### Encabezados (`<header>`)

El elemento `<header>` se utiliza para representar el encabezado de una sección o de todo el documento. Generalmente, contiene elementos como el logotipo del sitio, enlaces de navegación, información de contacto, etc. Solo debe haber un elemento `<header>` por sección de contenido.

```html
<header>
    <h1>Encabezado principal</h1>
    <nav>
        <ul>
            <li><a href="#">Inicio</a></li>
            <li><a href="#">Acerca de</a></li>
            <li><a href="#">Contacto</a></li>
        </ul>
    </nav>
</header>
```
### Sitio (`<footer>`)

Para codificar el pie de página de un sitio.

```html
<footer>
  <p>&copy;2022 Machine Learning Workshop, LLC. All rights reserved.</p>
</footer>
```
De manera similar a <header>, que el pie de página sea un punto de referencia depende del lugar en el que se anida el pie de página. Cuando se trata del pie de página del sitio, es un punto de referencia y debe contener la información que deseas que aparezca en cada página, como una declaración de derechos de autor, información de contacto y vínculos a tus políticas de privacidad y cookies. El role implícito para el pie de página del sitio es contentinfo. De lo contrario, el pie de página no tiene un rol implícito y no es un punto de referencia, como se muestra en la siguiente captura de pantalla de AOM en Chrome (que tiene un `<article>` con `<header>` y `<footer>` entre `<header>` y `<footer>`).

![AOM](https://i.postimg.cc/XYKJwJHK/the-accessibility-object.png)

### Secciones (`<section>`)

El elemento `<section>` se utiliza para agrupar contenido relacionado temáticamente en una página web. Puede contener cualquier tipo de contenido, como párrafos, listas, imágenes, etc. Es importante notar que `<section>` no implica ninguna jerarquía especial, sino que simplemente agrupa contenido relacionado.

```html
<section>
    <h2>Sección 1</h2>
    <p>Contenido de la sección 1...</p>
</section>

<section>
    <h2>Sección 2</h2>
    <p>Contenido de la sección 2...</p>
</section>
```

### Main (`<main>`)

Hay un solo elemento de punto de referencia <main>. El elemento <main> identifica el contenido principal del documento. Debe haber solo un <main> por página.

### Articulo (`<article>`)

Este elemento se utiliza para envolver un contenido independiente y autónomo, como una publicación de blog, un artículo de noticias, etc. Puede haber múltiples elementos `<article>` dentro de `<main>`.

### Aside (`<aside>`)

Este elemento se utiliza para definir contenido relacionado o secundario, como una barra lateral que contiene enlaces, anuncios, etc.

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ejemplo de HTML semántico</title>
</head>
<body>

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
            <h2>Artículo 1</h2>
            <p>Contenido del artículo 1...</p>
        </article>

        <article>
            <h2>Artículo 2</h2>
            <p>Contenido del artículo 2...</p>
        </article>
    </main>

    <aside>
        <h2>Barra lateral</h2>
        <p>Contenido de la barra lateral...</p>
    </aside>

    <footer>
        <p>Derechos de autor &copy; 2024 Mi Empresa</p>
    </footer>

</body>
</html>
```

### Jerarquía y uso conjunto

Es importante utilizar los elementos de manera semántica y correcta, estableciendo la jerarquía adecuada. Por ejemplo, un `<header>` puede contener múltiples `<h1>` encabezados principales, pero cada `<section>` debería comenzar con un `<h2>` encabezado secundario que describa el contenido de esa sección. Esto ayuda a los motores de búsqueda y a las tecnologías de asistencia a comprender mejor la estructura de la página.

```html
<header>
    <h1>Encabezado principal</h1>
    <nav>
        <ul>
            <li><a href="#">Inicio</a></li>
            <li><a href="#">Acerca de</a></li>
            <li><a href="#">Contacto</a></li>
        </ul>
    </nav>
</header>

<main>
    <section>
        <h2>Sección 1</h2>
        <p>Contenido de la sección 1...</p>
    </section>

    <section>
        <h2>Sección 2</h2>
        <p>Contenido de la sección 2...</p>
    </section>
</main>

<footer>
    <p>Derechos de autor © 2024 Mi Empresa</p>
</footer>
```

Utilizar adecuadamente los encabezados y las secciones en HTML proporciona una estructura clara y coherente a tu página web, mejorando la accesibilidad y la experiencia del usuario.

### Encabezados: `<h1>`-`<h6>`

Hay seis elementos de encabezado de sección: `<h1>`, `<h2>`, `<h3>`, `<h4>`, `<h5>` y `<h6>`. Cada uno representa uno de los seis niveles de encabezados de sección, donde `<h1>` es el nivel más alto o más importante y `<h6>` el más bajo.

Cuando un encabezado se anida en el banner de un documento `<header>`, es el encabezado de la aplicación o el sitio. Cuando se anida en `<main>`, ya sea que esté anidado o no dentro de una `<header>` en `<main>`, es el encabezado para esa página, no todo el sitio. Cuando se anida en `<article>` o `<section>`, es el encabezado de esa subsección de la página.