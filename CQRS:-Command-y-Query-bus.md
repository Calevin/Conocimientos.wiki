Un bus (QueryBus o CommandBus) será el encargado de trasladar el DTO (Command o Query) a su Handler correspondiente. El Handler finalmente invocará el caso de uso con la lógica de negocio correspondiente.

## Beneficios
* Los controladores están desacoplados de la lógica
* Quién mapea los valores de entrada a objetos del dominio ([VO](https://github.com/Calevin/Conocimientos/wiki/Arquitectura-Hexagonal:-Value-Objects)) para que el caso de uso los reciba es el Handler, de esta forma los controladores no conocen nada del dominio (mas desacoplamiento)
* Facilita la estrategia de procesamiento asincronico
* Facilita el envolvimiento de los casos de uso o handlers con middlewares que ejecuten lógicas transversales como logging, transaccionabilidad, etc. 