Un bus (QueryBus o CommandBus) será el encargado de trasladar el DTO (Command o Query) a su Handler correspondiente. El Handler finalmente invocará el caso de uso con la lógica de negocio correspondiente.

## Beneficios
* Los controladores están desacoplados de la lógica
* Quién mapea los valores de entrada a objetos del dominio ([VO](https://github.com/Calevin/Conocimientos/wiki/Arquitectura-Hexagonal:-Value-Objects)) para que el caso de uso los reciba es el Handler, de esta forma los controladores no conocen nada del dominio (mas desacoplamiento)
* Permite ejecuciones de lógica de negocio asíncronas
* Añade un punto de indirección único donde poder añadir middlewares con lógicas transversales a todos los casos de uso
* Unifica el punto de decisión de qué caso de uso ejecutar

## Responsabilidades del bus
* Mantener un listado de handlers.
* Saber a qué handler corresponde cada uno de los commands o queries.
* Hacer llegar el command o query al handler adecuado capaz de gestionarlo.
* Conectar diversas partes de la arquitectura del sistema:

-> Command bus: 
* Adaptadores ↔️ Dominio

-> Query bus: 
* Adaptadores ↔️ Dominio
* Dominio ↔️ Dominio

NOTA 1: En el Command bus no hay conexión dominio a dominio, la idea es que un comando tenga una *única* responsabilidad, si dicho caso de uso necesita otras acciones debe publicarse un evento y dichas acciones ejecutarse por los event handlers correspondientes.

NOTA 2: Los adaptadores son los puentes entre la aplicación y el servicio que requiere la aplicación, Ej. Los endpoints HTTP.

