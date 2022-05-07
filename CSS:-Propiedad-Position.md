## Valores posibles:
* static (por defecto)
* relative
* absolute
* fixed
* sticky
* inherit

Y va unido a las propiedades ```top, bottom, left, right``` (desplazamiento) y ```z-index``` (capas)

### static (por defecto.)
 El elemento sigue el flujo que le corresponde. Aunque use ```top, bottom, left,right o z-index``` NO las aplica.

### relative
Como static pero SÍ atiende ```top, bottom, left, right o z-index``` a partir de la posición que le corresponde por el flujo.

### fixed
Se le aplica ```top, bottom, left, right o z-index``` en relación al documento. No atiende al scroll. Permanece siempre en el mismo sitio.

### absolute
Se comporta como ```fixed``` pero en relación a la primera etiqueta antecesora que tenga ```position: relative```. 

### sticky
```relative``` hasta llegar a una posición de scroll y a partir de entonces fixed.

### inherit
La propiedad ```position``` no se propaga en cascada, Si queremos que sea así añadiremos el valor ```inherit``` a los hijos que queremos que hereden