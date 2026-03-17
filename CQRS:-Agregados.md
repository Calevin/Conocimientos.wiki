Un comando lanzado al Command Bus con la intención de realizar un cambio en el sistema, acabará siendo atendido por un único agregado (imaginemos un comando para añadir un producto al carrito). 

El agregado intentará completar la operación en forma de transacción pero en caso que no se pueda completar, lanzará una excepción.

Un comando lanzado al sistema sólo puede cambiar el estado en un agregado. Si intentamos que un comando aplique cambios en más de un agregado, el sistema no lo debe permitir. Cuando es necesario mas cambios se deben usar los eventos!