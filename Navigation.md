## Navegación

En HTML, la navegación se puede crear utilizando varios elementos y atributos que permiten a los usuarios moverse entre diferentes partes de un sitio web. Aquí hay algunas técnicas comunes para crear navegación en HTML:

1. **Enlaces (`<a>`)**: Los enlaces (`<a>`) son la forma más básica de navegación en HTML. Puedes usarlos para enlazar a otras páginas dentro de tu sitio web o a recursos externos.

   ```html
   <a href="/inicio">Inicio</a> |
   <a href="/acerca">Acerca</a> |
   <a href="/contacto">Contacto</a>
   ```

2. **Lista de navegación (`<ul>` y `<li>`)**: Puedes usar listas desordenadas (`<ul>`) o listas ordenadas (`<ol>`) junto con elementos de lista (`<li>`) para crear menús de navegación.

   ```html
   <ul>
       <li><a href="/inicio">Inicio</a></li>
       <li><a href="/acerca">Acerca</a></li>
       <li><a href="/contacto">Contacto</a></li>
   </ul>
   ```

3. **Elementos estructurales (`<nav>`, `<header>`, `<footer>`)**: HTML5 introduce elementos semánticos como `<nav>`, `<header>` y `<footer>` que ayudan a estructurar la página y su navegación de manera más clara.

   ```html
   <header>
       <h1>Nombre del Sitio</h1>
       <nav>
           <ul>
               <li><a href="/inicio">Inicio</a></li>
               <li><a href="/acerca">Acerca</a></li>
               <li><a href="/contacto">Contacto</a></li>
           </ul>
       </nav>
   </header>
   ```

4. **Menús desplegables**: Puedes implementar menús desplegables utilizando CSS y JavaScript para proporcionar una experiencia de navegación más interactiva.

   ```html
   <ul>
       <li>
           <a href="#">Productos</a>
           <ul>
               <li><a href="/productos/producto1">Producto 1</a></li>
               <li><a href="/productos/producto2">Producto 2</a></li>
           </ul>
       </li>
       <li><a href="/servicios">Servicios</a></li>
       <li><a href="/contacto">Contacto</a></li>
   </ul>
   ```

5. **Breadcrumbs (migas de pan)**: Son útiles para mostrar la ubicación actual del usuario en el sitio web y permitir la navegación hacia atrás.

   ```html
   <nav aria-label="breadcrumbs">
       <ol>
           <li><a href="/">Inicio</a></li>
           <li><a href="/productos">Productos</a></li>
           <li>Servicio 1</li>
       </ol>
   </nav>
   ```

Estas son solo algunas de las formas en que puedes crear navegación en HTML. La elección de la técnica adecuada depende de tus necesidades específicas y del diseño de tu sitio web.