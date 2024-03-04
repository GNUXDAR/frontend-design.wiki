En HTML, las tablas se utilizan para organizar datos en filas y columnas. La estructura básica de una tabla incluye los elementos `<table>`, `<tr>` (fila), `<th>` (celda de encabezado) y `<td>` (celda de datos). Aquí tienes un ejemplo básico de cómo crear una tabla en HTML:

```html
<table>
    <tr>
        <th>Nombre</th>
        <th>Edad</th>
        <th>País</th>
    </tr>
    <tr>
        <td>Juan</td>
        <td>30</td>
        <td>España</td>
    </tr>
    <tr>
        <td>María</td>
        <td>25</td>
        <td>México</td>
    </tr>
</table>
```

En este ejemplo:

- `<table>` define la tabla en sí misma.
- `<tr>` define una fila dentro de la tabla.
- `<th>` define una celda de encabezado dentro de una fila. Por lo general, se utiliza en la primera fila para indicar los encabezados de cada columna.
- `<td>` define una celda de datos dentro de una fila. Se utiliza para mostrar los datos en las filas siguientes a los encabezados.

También puedes agregar atributos a las etiquetas de tabla para controlar su apariencia (aconsejable dejar esto a CSS) y comportamiento, como `border` para establecer el ancho del borde de la tabla, `cellpadding` para agregar espacio dentro de las celdas y `cellspacing` para agregar espacio entre las celdas:

```html
<table border="1" cellpadding="5" cellspacing="0">
    <!-- Contenido de la tabla -->
</table>
```

Además, las tablas pueden ser más complejas, con celdas combinadas, colores alternos de fila, y otros estilos aplicados a través de CSS. Sin embargo, es importante usar tablas solo cuando sea apropiado para organizar datos tabulares y evitar su uso excesivo para la estructura de la página. Las tablas son excelentes para presentar datos en filas y columnas, pero para diseño y maquetación generalmente se prefieren otras técnicas, como el uso de CSS y diseño responsive.

Además de los elementos básicos de una tabla ( `<table>`, `<tr>`, `<th>`, y `<td>`), HTML proporciona otros elementos que pueden ser útiles para estructurar y dar contexto a las tablas. Aquí te muestro cómo se pueden utilizar:

1. **`<caption>`**: Este elemento se utiliza para proporcionar un título o una descripción breve de la tabla.

```html
<table>
    <caption>Lista de Alumnos</caption>
    <tr>
        <th>Nombre</th>
        <th>Edad</th>
        <th>País</th>
    </tr>
    <!-- Filas de la tabla -->
</table>
```

2. **`<tbody>`**: Este elemento agrupa el contenido principal de la tabla, excluyendo los encabezados de la tabla (`<th>`), que se utilizan en la primera fila. Aunque es opcional, puede ser útil para organizar el contenido, especialmente si se combinan con los elementos `<thead>` y `<tfoot>`.

```html
<table>
    <thead>
        <tr>
            <th>Nombre</th>
            <th>Edad</th>
            <th>País</th>
        </tr>
    </thead>
    <tbody>
        <!-- Filas de la tabla -->
    </tbody>
</table>
```

3. **`<tfoot>`**: Este elemento se utiliza para agregar filas de resumen o de pie de página debajo del cuerpo principal de la tabla. Por ejemplo, puede contener totales o estadísticas.

```html
<table>
    <thead>
        <tr>
            <th>Nombre</th>
            <th>Edad</th>
            <th>País</th>
        </tr>
    </thead>
    <tbody>
        <!-- Filas de la tabla -->
    </tbody>
    <tfoot>
        <tr>
            <td colspan="3">Total de Alumnos: 2</td>
        </tr>
    </tfoot>
</table>
```

4. **Atributo `colspan` y `rowspan`**: Estos atributos se utilizan para fusionar celdas horizontalmente (`colspan`) o verticalmente (`rowspan`), respectivamente. Pueden ser útiles para combinar celdas en situaciones donde se requiera una mayor complejidad en la estructura de la tabla.

```html
<table>
    <tr>
        <td colspan="2">Celda fusionada horizontalmente</td>
    </tr>
    <tr>
        <td rowspan="2">Celda fusionada verticalmente</td>
        <td>Contenido</td>
    </tr>
    <tr>
        <td>Contenido</td>
    </tr>
</table>
```

Estos elementos y atributos adicionales proporcionan una mayor flexibilidad y control sobre la estructura y el contenido de las tablas en HTML.