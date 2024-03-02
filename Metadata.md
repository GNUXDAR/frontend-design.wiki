## Metadatos en HTML

Los metadatos en HTML son fragmentos de información que proporcionan detalles sobre el documento HTML en sí mismo. Estos metadatos son datos sobre datos, y son utilizados por los navegadores web, motores de búsqueda y otros servicios para entender y procesar el contenido del documento. Los metadatos en HTML son componentes esenciales que se encuentran en la sección `<head>` de un documento HTML. La etiqueta <meta> se utiliza para definir metadatos que no pueden representarse con otros elementos como `<title>, <link>, <script>, o <style>`.  Aquí hay algunos ejemplos comunes de metadatos en HTML:

1. **`<meta charset="UTF-8">`:** Este metadato especifica la codificación de caracteres del documento, que es importante para asegurar que los caracteres especiales y letras de diferentes idiomas se muestren correctamente.

```html
<meta charset="UTF-8">
```

2. **`<meta name="viewport" content="width=device-width, initial-scale=1.0">`:** Este metadato define cómo se debe mostrar la página en dispositivos móviles, ajustando el ancho de la página al ancho del dispositivo y estableciendo el nivel de zoom inicial.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

3. **`<meta name="description" content="Descripción de la página">`:** Este metadato proporciona una breve descripción del contenido de la página, que a menudo se muestra en los resultados de búsqueda.

```html
<meta name="description" content="Bienvenido a nuestra página web. Ofrecemos una variedad de servicios de alta calidad.">
```

4. **`<meta name="keywords" content="palabra clave 1, palabra clave 2, palabra clave 3">`:** Este metadato proporciona una lista de palabras clave que están relacionadas con el contenido de la página. Aunque ya no es tan relevante para los motores de búsqueda modernos, algunos motores de búsqueda pueden todavía tenerlo en cuenta.

```html
<meta name="keywords" content="servicios, productos, empresa, clientes">
```

5. **`<meta name="author" content="Nombre del autor">`:** Este metadato especifica el nombre del autor del documento.

```html
<meta name="author" content="Arturo Cabrera">
```

6. **`<title>`:** Aunque no se considera un metadato en sí mismo, el elemento `<title>` dentro del `<head>` del documento HTML también proporciona información importante sobre el contenido del documento, ya que define el título que se muestra en la pestaña del navegador.

```html
<title>Título de la página</title>
```

Estos son solo algunos ejemplos de metadatos comunes en HTML. Los metadatos son una parte esencial de la optimización de motores de búsqueda (SEO) y ayudan a mejorar la accesibilidad y la comprensión del contenido de una página web.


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