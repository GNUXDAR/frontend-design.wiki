## Metadatos en HTML

Los metadatos en HTML son componentes esenciales que se encuentran en la sección `<head>` de un documento HTML. La etiqueta <meta> se utiliza para definir metadatos que no pueden representarse con otros elementos como `<title>, <link>, <script>, o <style>`.

### Etiquetas `<meta>` Obligatorias

Las etiquetas `<meta>` obligatorias incluyen la declaración del conjunto de caracteres y la metaetiqueta de la vista del puerto.

### Directivas de Pragma y Metadatos con Nombre

Las directivas de pragma describen cómo se debe analizar una página, mientras que los metadatos con nombre incluyen información como la descripción, el color del tema y las palabras clave.

La directiva pragma más común es la directiva refresh.
&lt;meta http-equiv="refresh" content="60; https://arturocabrera.com" /&gt;

### ¿Por qué no se recomiendan las palabras clave?

Google ya no recomienda el uso de la metaetiqueta de palabras clave debido al abuso por parte de los vendedores de SEO.  
Sin embargo, el valor description es útil para SEO.  
`<meta name="description"`
  `content="un sitio web para hablar de programacion y tecnologia" />`

#### Robots
Si no quieres que los motores de búsqueda indexen tu sitio, puedes informarlos  
`<meta name="robots" content="noindex, nofollow" /> ` 

valor predeterminado:  
`<meta name="robots" content="index, follow" /> ` 

#### Color del tema
Para establecer el color del tema en el tono azul del color de fondo de nuestro sitio, incluye lo siguiente:  
`<meta name="theme-color" content="#226DAA" />`

#### Open Graph
[Open Graph](https://ogp.me/) y otros protocolos de metaetiquetas similares se pueden usar para controlar la manera en que los sitios de redes sociales, como Twitter, LinkedIn y Facebook, muestran los vínculos a tu contenido.  
`<meta property="og:title" content="Arturo Cabrera" /> ` 
`<meta property="og:description" content="Desarrollador web, Freelancer, Programador, Emprendedor, PHP, Laravel, Magento2 y autodidacta son las palabras claves que me caracterizan" /> ` 
`<meta property="og:image" content="https://arturocabrera.com/store/assets/img/logo2.png" /> ` 
`<meta property="og:image:alt" content="imagen corporativa" />`

### Ejemplo de Uso

Aquí tienes un ejemplo de cómo se pueden usar las metaetiquetas para optimizar la apariencia de un sitio web en las redes sociales, como Facebook y Twitter.


## Conclusión

Los metadatos en HTML desempeñan un papel importante en la optimización de motores de búsqueda, la presentación en redes sociales y la experiencia del usuario. Es importante incluirlos adecuadamente para mejorar la visibilidad y la accesibilidad de tu sitio web.