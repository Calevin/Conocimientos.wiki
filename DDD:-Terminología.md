### DDD terminology

* **Aggregate**: _EN: A root entity representing the hierarchy of objects. Generally, it represents a transaction boundary._
<br>ES: Un agregado DDD es un conjunto de objetos de dominio que se pueden tratar como una sola unidad. Un ejemplo puede ser un pedido y sus artículos, estos serán objetos separados, pero es útil tratar el pedido (junto con sus artículos) como un agregado único. Es un elemento **conceptual** (no hay fichero físico que lo represente).

* **Bounded Context**: _EN: A logical boundary of the business context in a domain._ 
<br>ES: Son un reflejo de la estructura organizacional que ya tiene la empresa. Si bien un equipo puede tener mas de un Bounded Context, Nunca dos equipos deberían tocar un mismo Bounded Context.

* **Domain**: EN: A company’s overall business domain.

* **Entity**: _EN: A domain object that has an identity. For example, a product can be identified using a product id._ <br>ES: Tiene entidad (un identificador)

* **Event sourcing**: Persistir el estado de un agregado en forma de secuencia ordenada de eventos que se habían aplicado al agregado.

* **Evento de dominio**: Mensaje que representa algo que ha pasado en el sistema.

* **Factory**: _EN: A factory is an object with methods for directly creating domain objects._ <br>ES: Las entidades se encapsulan en esta factorias las cuales los construyen.

* **Módulo**: Se trata de la organización del código en una unidad funcional desde un punto de vista de negocio

* **Proyección**: Vista de un conjunto de datos. Por ejemplo, una proyección de las facturas de nuestros usuarios podría ser una tabla en la bbdd con todos los datos de las facturas

* **Repository**: _EN: Objects that retrieve or persist domain objects to or from the data store._ 
<br>ES: Capa de persistencia (MySql, Redis, archivo, etc).

* **Service**: an object that implements some logic that doesn’t fit into a single entity. Services are stateless.

* **Subdomain**: a fine-grained area of the business domain. All the subdomains together add up to the company’s business domain.

* **Ubiquitous language**: _EN: A language shared by the team, developers, domain experts, and other participants._ 
<br>ES: Lenguaje marco con suficiente semántica y rigurosidad para que sea entendido transversalmente entre todas las personas de la organización. "Tal como habla el negocio reflejarlo en el codigo".

* **Value Object**: _EN: An object (for example, money) that’s identified by its value._ 
<br>ES: Objetos que representan conceptos. Cada concepto concreto es representado por la suma de todas las propiedades del objeto. No tienen identificador, viene identificado por el valor que contiene, por ejemplo un color, si es azul y cambia a rojo ya no es el mismo elemento, si un usuario (entidad) cambia de email sigue siendo el mismo usuario igual.

### Fuente 
https://pankaj02.medium.com/restful-microservices-with-spring-boot-and-kubernetes-2608cf35520b