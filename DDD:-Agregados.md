**_Son conceptos, operaciones y flujos de negocio representados en forma de entidades._**

Los agregados son la raíz de toda funcionalidad que vayamos a desarrollar.

En estas entidades recae la representación de las operaciones y flujos de negocio. 

**Son las encargadas de gestionar estados.**

Las unidades mínimas de cambio de estado o transacciones tienen que estar representadas en un agregado. Por lo tanto, debemos analizar un flujo de negocio, seccionándolo hasta encontrar las unidades mínimas de cambio de estado (transacciones) que lo componen y a su vez encontrar aquellos agregados (entidades) que tienen sentido semántico en el negocio y que ligan las transacciones analizadas.

## Ejemplo
Ejemplo en una plataforma de cursos siempre que queramos interactuar con Lessons lo haremos a través de Course.
Y si queremos acceder al nombre de la lección no haremos una llamada del tipo ```course->lesson->name``` sino que lo haremos a través de un método ```lessonName()``` (no nos acoplaremos a cada uno de estos elementos encadenados), dentro de este Aggregate tendremos un Aggregate Root, que en este caso será Course

## Application services

El problema aparece cuando necesitamos información externa al agregado para poder completar lógicas de negocio. Imaginad que por ejemplo antes de crear un carrito al usuario queremos ver si el usuario ya tenía un carrito. Necesitaremos lanzar una query para poder hacer esa consulta.

La pieza que va a contener ese código será un application service que vamos a situar antes del agregado.