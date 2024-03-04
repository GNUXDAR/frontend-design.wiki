## APIs de HTML

Las APIs de HTML, también conocidas como interfaces de programación de aplicaciones, proporcionan funcionalidades adicionales y acceso a características específicas de la plataforma a través de JavaScript. Estas APIs permiten a los desarrolladores web crear aplicaciones interactivas, acceder a dispositivos de hardware, manipular el DOM, gestionar eventos y realizar muchas otras tareas. Aquí tienes una lista de algunas APIs de HTML comunes y sus funcionalidades:

1. **API del DOM (Document Object Model)**: Permite acceder y manipular la estructura de un documento HTML utilizando JavaScript. Proporciona métodos para agregar, eliminar, modificar y acceder a elementos del DOM.

![DOM](https://i.postimg.cc/LX76Pw3w/mlw-node-tree-showing.png)

2. **API de Geolocalización**: Permite a las aplicaciones web acceder a la ubicación física del usuario utilizando el GPS del dispositivo o la información de red.

3. **API de Canvas**: Permite a las aplicaciones web generar gráficos y animaciones dinámicas mediante la manipulación de gráficos rasterizados utilizando JavaScript.

4. **API de Audio y Video**: Proporciona funcionalidades para reproducir, pausar, detener y controlar la reproducción de audio y video dentro de una página web.

5. **API de Historial y Navegación**: Permite a las aplicaciones web manipular el historial del navegador, navegar hacia adelante o hacia atrás en el historial y detectar cambios en la URL.

6. **API de Almacenamiento Web**: Proporciona mecanismos para almacenar datos localmente en el navegador del usuario, como localStorage y sessionStorage.

7. **API de Drag and Drop**: Permite a las aplicaciones web implementar funcionalidades de arrastrar y soltar para mover elementos HTML en la página.

8. **API de Notificaciones**: Permite a las aplicaciones web mostrar notificaciones al usuario, como alertas, mensajes y solicitudes de permisos.

9. **API de WebSockets**: Proporciona una interfaz para crear conexiones bidireccionales entre el navegador y un servidor web, lo que permite una comunicación en tiempo real entre el cliente y el servidor.

10. **API de WebGL**: Permite a las aplicaciones web renderizar gráficos 3D interactivos utilizando la GPU del dispositivo.

Estas son solo algunas de las APIs de HTML más comunes, pero existen muchas más que proporcionan funcionalidades adicionales para la creación de aplicaciones web modernas y potentes. Cada API tiene su propio conjunto de métodos, eventos y características que los desarrolladores pueden utilizar para mejorar la experiencia del usuario y la funcionalidad de sus aplicaciones web.

Las herramientas del navegador no proporcionan visualizaciones de árbol como la anterior, pero puedes ver los nodos en el inspector de elementos.

![inspector del elemento](https://i.postimg.cc/Y0KZJBN1/the-domaria.png)

La representación en árbol que se puede inspeccionar en las herramientas para desarrolladores del navegador es el árbol de accesibilidad. El AOM se basa en el DOM. Del mismo modo, el árbol de accesibilidad contiene objetos que representan todos los elementos, atributos y nodos de texto del lenguaje de marcado:

### APIs de  elementos

Puedes usar interfaces HTML para acceder a información sobre los atributos de un elemento. Por ejemplo, podemos usar [HTMLImageElement.alt](https://developer.mozilla.org/docs/Web/API/HTMLImageElement/alt) para obtener los atributos alt de todas las imágenes:

```js
let allImages = document.querySelectorAll('img');
allImages.forEach((imageInstance) => {
  console.log(imageInstance.alt);
});
```

### Interfaces de elementos

Las "Interfaces de Elementos Disponibles" (en inglés, "HTML Element Interfaces") son descripciones de las características y comportamientos de los elementos HTML dentro del Modelo de Objeto del Documento (DOM) en JavaScript. Estas interfaces proporcionan una forma consistente y programática de interactuar con los elementos HTML en una página web. A través de estas interfaces, los desarrolladores pueden acceder a propiedades y métodos que les permiten modificar dinámicamente el contenido y el comportamiento de los elementos HTML.

Aquí hay algunas interfaces de elementos HTML comunes junto con sus propiedades y métodos asociados:

1. **HTMLElement**: Esta es la interfaz base para todos los elementos HTML. Proporciona propiedades y métodos genéricos que son comunes a todos los elementos, como `id`, `className`, `style`, `setAttribute()`, `addEventListener()`, entre otros.

2. **HTMLInputElement**: Esta interfaz representa un elemento de entrada de formulario, como un campo de texto, un botón de radio o una casilla de verificación. Proporciona acceso a propiedades específicas del tipo de entrada, como `value`, `checked`, `disabled`, `autofocus`, entre otros.

3. **HTMLAnchorElement**: Representa un elemento `<a>` (hipervínculo). Proporciona acceso a propiedades como `href`, `target`, `rel`, `innerText`, `download`, etc.

4. **HTMLImageElement**: Representa un elemento `<img>` (imagen). Proporciona acceso a propiedades como `src`, `alt`, `width`, `height`, etc.

5. **HTMLVideoElement**: Representa un elemento `<video>`. Proporciona propiedades y métodos para controlar la reproducción de videos, como `play()`, `pause()`, `currentTime`, `volume`, `muted`, etc.

6. **HTMLAudioElement**: Similar a `HTMLVideoElement`, pero para elementos de audio `<audio>`. Proporciona propiedades y métodos para controlar la reproducción de audio.

7. **HTMLDivElement**: Representa un elemento `<div>`. Proporciona acceso a propiedades y métodos comunes para elementos de bloque, como `innerHTML`, `innerText`, `appendChild()`, etc.

8. **HTMLSpanElement**: Representa un elemento `<span>`. Proporciona acceso a propiedades y métodos comunes para elementos de línea, similar a `HTMLDivElement`.

Estas son solo algunas de las interfaces de elementos HTML disponibles en el DOM. Cada tipo de elemento tiene su propia interfaz que define las propiedades y métodos específicos que se pueden usar para interactuar con ese tipo de elemento. Al comprender estas interfaces, los desarrolladores pueden crear scripts más eficientes y poderosos para manipular el contenido de una página web de manera dinámica.