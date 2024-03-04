## Encabezados y Secciones

Los encabezados y las secciones son dos conceptos importantes en HTML que se utilizan para estructurar y organizar el contenido de una página web de manera semántica y accesible.

### Estructura del documento
![estructura de documento](https://i.postimg.cc/15tf1szs/a-layout-a-header-three-31026f6b6c4b4-856.png)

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

Si estás creando un blog, es posible que tengas una serie de artículos en `<main>`:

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

Cuando se emplean elementos semánticos, los navegadores pueden crear árboles de accesibilidad significativos, lo que permite a los usuarios de lectores de pantalla navegar con mayor facilidad. En este caso, se proporcionan banner y contentinfo a través de un sitio <header> y `<footer>`. Los elementos nuevos que se agregan aquí incluyen `<main>`, `<aside>` y `<article>`; además, `<h1>` y `<nav>`, que usaste antes, y `<section>`, que aún no usaste.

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
### Secciones (`<footer>`)

```html
<footer>
  <p>&copy;2022 Machine Learning Workshop, LLC. All rights reserved.</p>
</footer>
```
De manera similar a `<header>`, que el pie de página sea un punto de referencia depende del lugar en el que se anida el pie de página. Cuando se trata del pie de página del sitio, es un punto de referencia y debe contener la información que deseas que aparezca en cada página, como una declaración de derechos de autor, información de contacto y vínculos a tus políticas de privacidad y cookies. El role implícito para el pie de página del sitio es contentinfo. De lo contrario, el pie de página no tiene un rol implícito y no es un punto de referencia, como se muestra en la siguiente captura de pantalla de AOM en Chrome (que tiene un `<article>` con `<header>` y `<footer>` entre `<header>` y `<footer>`).

![AOM](https://i.postimg.cc/XYKJwJHK/the-accessibility-object.png)

En esta captura de pantalla, hay dos pies de página: uno en un `<article>` y otro en el nivel superior. El pie de página de nivel superior es un punto de referencia con la función implícita de contentinfo. El otro pie de página no es un punto de referencia. Chrome lo muestra como `FooterAsNonLandmark;` Firefox lo muestra como section.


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