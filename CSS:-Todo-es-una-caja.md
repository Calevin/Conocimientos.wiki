Una de los conceptos más importantes que debemos recordar a la hora de elaborar CSS es que todos y cada uno de los elementos de mi página web son cajas.

Significa que todos los elementos que representan algo en HTML tiene la siguiente estructura visual:

Con ese modelo debemos por lo tanto distinguir la siguientes zonas:

* El **contenido** que es lo "importante", el texto en las etiquetas de texto, la imagen en las etiquetas de imagen etc..
* El **padding** que es la distancia que existe entre el contenido y el borde de la caja.
* El **borde** (border) que es el elemento que marca la división entre el elemento y el resto de los elementos de la página.
* El **margen** (margin) que es la distancia entre el elemento y el resto de los elementos de la página.

### Comportamiento de las cajas
de manera general podemos distinguir entre elementos en bloque y el elementos en línea.

### En bloque 
Los elementos en bloque son elementos que, independientemente de la anchura que tengan, se separan verticalmente de los elementos anteriores y posteriores. Es como si “provocaran” un salto de línea antes y uno después (figuradamente hablando).

### En línea 
En cambio, los elemento en línea se van sucediendo a lo largo de la misma línea, mientras caben, uno detrás de otro y de izquierda a derecha (al menos en nuestro idioma). Cuando no caben pasan a la línea siguiente. Digamos que "fluyen" dependiendo de la anchura de la pantalla de nuestro navegador.

### Display
No todas las cajas se comportan igual, el comportamiento viene determinado por la propiedad CSS **display**.

Cada etiqueta tiene un valor por defecto para esta propiedad pero, para conseguir lo que el diseño que queremos, podremos modificarlas si lo estimamos necesario. Los valores que puede tomar son muchos pero los más usados son:

* ```inline```
* ```inline-block```
* ```block```
* ```none```
* Valores relacionados con tablas (veremos una lista detallada más abajo).
* Valores ```flex``` y ```grid```

### Elementos ```inline``` e ```inline-block```
* Los elementos ```inline``` no rompen el flujo de la línea y se van colocando uno detrás de otro mientras caben. Aceptan ```margin``` y ```padding``` pero solo se tienen en cuenta los valores horizontales. Ignoran width y height. Ejemplos: ```<span>,<img>,<a>, <b>, etc...```

* Los elementos ```inline-block``` funcionan exactamente como los anteriores pero podremos asignarles ```width``` y ```height```.

### Elementos en bloque
Los elementos en bloque rompen el flujo de la línea y provocan “un salto de línea” tanto anterior como posterior. Por defecto, si no lo especificamos, ocuparán toda la anchura de la etiqueta que los contiene, la etiqueta contenedora. Ejemplos: ```<h1>,<p>,<section>,<div>,<li>,<nav>, etc, ...```

### Elementos con valor ```none``` en la propiedad ```display```
Son elementos que desaparecen de la página. No dejan un espacio vacío aunque siguen en el código HTML. La propiedad ```visibility:hidden``` sí que se deja ese hueco aunque no se muestre.

### Elementos con valores relativos a tablas en la propiedad display
Al poner uno de estos valores en la propiedad display a una etiqueta HTML esta etiqueta simulará el comportamiento del elemento de tabla análogo. De esta manera tenemos los siguientes posibles valores. ```table, table-row, table-cell, table-caption, table-column, table-colgroup, table-header-group, table-footer-group, table-row-group```


