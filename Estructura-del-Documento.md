La estructura básica de un documento HTML sigue un formato estándar que incluye elementos esenciales para definir la página web. Aquí tienes una estructura típica de documento HTML:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Título de la página</title>
    <!-- Enlaces a hojas de estilo CSS -->
    <link rel="stylesheet" href="estilos.css">
</head>
<body>
    <!-- Contenido de la página -->
    <header>
        <h1>Encabezado de la página</h1>
        <nav>
            <!-- Menú de navegación -->
            <ul>
                <li><a href="#inicio">Inicio</a></li>
                <li><a href="#servicios">Servicios</a></li>
                <li><a href="#contacto">Contacto</a></li>
            </ul>
        </nav>
    </header>
    
    <main>
        <!-- Contenido principal de la página -->
        <section id="inicio">
            <h2>Sección de inicio</h2>
            <p>Bienvenido a nuestra página web.</p>
        </section>
        
        <section id="servicios">
            <h2>Nuestros servicios</h2>
            <ul>
                <li>Servicio 1</li>
                <li>Servicio 2</li>
                <li>Servicio 3</li>
            </ul>
        </section>
        
        <section id="contacto">
            <h2>Contacto</h2>
            <!-- Formulario de contacto -->
            <form action="/enviar" method="post">
                <label for="nombre">Nombre:</label>
                <input type="text" id="nombre" name="nombre">
                <label for="email">Email:</label>
                <input type="email" id="email" name="email">
                <label for="mensaje">Mensaje:</label>
                <textarea id="mensaje" name="mensaje"></textarea>
                <button type="submit">Enviar</button>
            </form>
        </section>
    </main>
    
    <!-- Pie de página -->
    <footer>
        <p>Derechos de autor &copy; 2024 Nombre de la empresa.</p>
    </footer>
</body>
</html>
```

Aquí hay una explicación de los elementos principales:

- `<!DOCTYPE html>`: Define la versión de HTML que está utilizando el documento.
- `<html>`: Elemento raíz que contiene todo el contenido de la página.
- `lang`: El atributo de idioma lang que se agrega a la etiqueta `<html>` define el idioma principal del documento. Codigo de idioma ISO seguido de la región (opcional). Por ejemplo, el francés es muy diferente en Canadá (fr-CA) y Burkina Faso (fr-BF)
- `<head>`: Contiene meta-información sobre el documento, como el título de la página, enlaces a hojas de estilo CSS, metadatos, etc.
- `<meta charset="UTF-8">`: (Dentro de head) Define la codificación de caracteres del documento como UTF-8, que incluye la mayoría de los caracteres escritos en diferentes idiomas.
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">`: (Dentro de head) Especifica cómo se debe mostrar la página en dispositivos móviles.
- `<title>`: (Dentro de head) Define el título de la página que se muestra en la pestaña del navegador.
- `<link rel="stylesheet" href="estilos.css">`: (Dentro de head) Enlace a una hoja de estilos externa para aplicar estilos CSS al documento.
- `<body>`: Contiene todo el contenido visible de la página.
- `<header>`, `<main>`, `<footer>`: Secciones estructurales de la página.
- `<nav>`: Define un área de navegación que generalmente contiene enlaces a diferentes secciones de la página.
- `<section>`: Define una sección de contenido independiente en la página.
- `<form>`: Define un formulario que permite al usuario enviar datos al servidor.
- `<input>`, `<textarea>`, `<button>`: Elementos de formulario para la entrada de datos y envío de formularios.

Esta estructura proporciona un marco básico sobre el cual construir una página web, pero puede adaptarse y ampliarse según las necesidades específicas del proyecto.

> Nota: Los estilos, la capa de presentación, son el campo de acción de CSS. Aquí, estamos analizando cómo adjuntar tus estilos a la capa de contenido, tu HTML. Si te interesa el CSS del código anterior, busca las [capas de cascada](https://developer.mozilla.org/docs/Learn/CSS/Building_blocks/Cascade_layers) y las [propiedades personalizadas](https://developer.mozilla.org/docs/Web/CSS/Using_CSS_custom_properties).

