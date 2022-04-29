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

