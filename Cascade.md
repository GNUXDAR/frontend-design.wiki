![cascade important](https://i.postimg.cc/pXjR9GvT/The-CSS-Cascade.png)

### Origen
El CSS que escribes no es el único que se aplica a una página. La cascada tiene en cuenta el origen del CSS. Este origen incluye la hoja de estilo interna del navegador, los estilos agregados por las extensiones del navegador o el sistema operativo, y el CSS creado. El orden de especificidad de estos orígenes, desde el menos específico hasta el más específico, es el siguiente:

1. **Estilos de la base de usuario-agente.** Estos son los estilos que tu navegador aplica a los elementos HTML de forma predeterminada.
2. **Estilos de usuario locales**. Estas pueden provenir del nivel del sistema operativo, como un tamaño de fuente base, o una preferencia de movimiento reducido. También pueden provenir de extensiones del navegador, como una extensión del navegador que permite que un usuario escriba su propio CSS personalizado para una página web.
3. **CSS creado.** El CSS que creas
4. **Autor: !important**. Cualquier !important que agregues a las declaraciones creadas.
5. ** Estilos de usuario local !important.** Cualquier !important que provenga del nivel del sistema operativo o de la CSS a nivel de la extensión del navegador
6. **Usuario-agente !important.** Cualquier !important definido en el CSS predeterminado que proporciona el navegador


![css acumulativo](https://i.postimg.cc/PxSzQ5QX/La-cascada-acumulative-css-web-dev.png)

## Cascada

La cascada en CSS se refiere al proceso mediante el cual se resuelven los conflictos y se aplican los estilos a los elementos HTML. Este proceso sigue una serie de reglas definidas por el estándar CSS para determinar qué estilos se aplicarán a un elemento específico.

El término "cascada" se refiere a la idea de que los estilos se aplican en capas o niveles, y que los estilos definidos en un nivel superior pueden ser sobrescritos por estilos definidos en niveles inferiores. Este proceso de cascada permite que los estilos se hereden y se modifiquen de manera sistemática, lo que brinda flexibilidad y control sobre el diseño y la apariencia de una página web.

La cascada en CSS sigue estas reglas generales:

1. **Especificidad**: Los estilos más específicos tienen prioridad sobre los estilos menos específicos. Por ejemplo, un estilo definido para un ID (`#id`) tiene más prioridad que un estilo definido para una clase (`.clase`) o un elemento (`elemento`).

2. **Orden de declaración**: Los estilos que se declaran más tarde en el archivo CSS sobrescriben los estilos que se declaran anteriormente para el mismo elemento. Esto significa que los estilos definidos en un archivo CSS vinculado posteriormente tendrán prioridad sobre los estilos definidos en un archivo vinculado anteriormente.

3. **Importancia**: Algunas reglas CSS tienen una importancia mayor que otras. Por ejemplo, los estilos definidos en una hoja de estilo interna (`<style>`) tienen más prioridad que los estilos definidos en una hoja de estilo externa (`<link>`). Además, los estilos definidos en línea (`style="..."`) tienen la mayor prioridad y sobrescribirán cualquier otro estilo definido.

4. **Herencia**: Algunos estilos se heredan de los elementos padres a los elementos hijos. Esto significa que un elemento hijo puede heredar estilos de su elemento padre, a menos que se anule explícitamente.

La comprensión de la cascada en CSS es fundamental para el desarrollo web, ya que te permite controlar de manera efectiva cómo se aplican los estilos a los elementos HTML y resolver conflictos cuando los estilos entran en conflicto.

### Dev Tools
![dev tools](https://i.postimg.cc/Y9X2r5MD/an-image-browser-devtool.png)

Si el CSS que esperabas aplicar no aparece, quiere decir que no coincide con el elemento. En ese caso, debes buscar en otro lugar, ya sea porque hay un error tipográfico en el nombre de una clase o un elemento, o de alguna CSS no válida.

