Event Sourcing hace referencia a sistemas donde el estado de la aplicación completa es almacenado como una secuencia de eventos. Aquí, el termino evento se refiere al “cambio de estado”, no es solamente una “notificación”.

Las aplicaciones persisten los eventos en un Event Store, que es una base de datos de eventos. En lugar de almacenar el estado actual de la aplicación directamente campos de una tabla en la base de datos, los eventos son almacenados cronológicamente y pueden ser usados para reconstruir el estado actual en memoria si fuera necesario.

Como ya nos decía Martin Fowler en un [post original del año 2005](https://martinfowler.com/eaaDev/EventSourcing.html): “Event Sourcing ensures that all changes to application state are stored as a sequence of events”

## Teoria
Cuando implementamos CQRS y necesimos aplicar cambios en nuestro sistema, enviamos comandos que acaban desencadenando en eventos los cambios de estado necesarios para satisfacer al comando. 
**Por lo tanto el estado actual de un agregado es la suma de los de eventos lanzados por los comandos.**
Persistir el estado de esa forma, como una lista de eventos, es a lo que vamos a llamar Event Sourcing.

En resumen, podemos decir que el “presente” de un agregado es el “plegado” (fold) sobre su historia.

Llevándolo a la práctica, vamos a disponer de un repositorio (event store) que nos ofrecerá dos operaciones respecto a un determinado identificador (clave primaria) de un agregado:
* Load: Nos entregará el listado ordenado de todos los eventos que se han aplicado al agregado.
* Apply: Añadirá un nuevo evento a la secuencia de eventos que componen el estado del agregado.

IMPORTANTE: Buscar un evento por una propiedad que no sea el identificador del agregado es una consulta y esa responsabilidad recae sobre el subsistema de lectura. Los agregados forman parte del subsistema de escritura y solo necesitan disponer del último estado para ejecutar un nuevo comando.

### Beneficios
* Solventa el problema de consistencia de datos en arquitectura de microservicios/NoSQL (sin transacciones). Aprovechando que el estado del agregado es una secuencia de eventos, se añade al evento a guardar un número de secuencia para detectar intentos de modificar un mismo agregado de forma concurrente. (Optimistic concurrency control).
* Elimina el [problema de mapeo Objeto/Relacional](https://en.m.wikipedia.org/wiki/Object-relational_impedance_mismatch) ya que las entidades pueden contener propiedades de cualquier tipo ya que lo que se serializa son los eventos que contienen tipos escalares.
* Se explicitan los cambios de estado.
* Simple
* Preserva la historia: Facilita auditorías + Facilita la depuración + Facilita la implementación de requerimientos futuros.
* Menor uso de loggers para anotar lo que ha ocurrido en nuestra aplicación ya que los mismos eventos nos proporcionan esa información.


