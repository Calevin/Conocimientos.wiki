## El Evento de Dominio
En el contexto de Domain-Driven Design (DDD), un Evento de Dominio es una notificación de que algo relevante ha sucedido en el negocio. No se trata de un cambio técnico (como un clic en un botón), sino de un hecho con significado para los expertos del dominio que ya ha ocurrido y es inmutable.

Características principales:
* **Nombre en pasado**: Se nombran usando verbos que indican finalización, por ejemplo: PedidoCapturado, FacturaGenerada o EnvíoDespachado.
* **Inmutabilidad**: Como representan algo que ya pasó, no pueden ser alterados.
* **Contenido**: Transportan los datos necesarios (payload) para que otros interesados puedan reaccionar a ese cambio de estado sin necesidad de consultar la base de datos inmediatamente.