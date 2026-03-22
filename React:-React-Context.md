React Context permite manejar estados globales y facilita la comunicación entre componentes, eliminando el tedioso proceso de prop-drilling, el cual consiste en pasar datos a través de una cascada de componentes.

## Implementación básica de React Context
* Creación del contexto: Utilizamos React.createContext para crear un nuevo contexto.
* Provider y Consumer: El contexto brinda dos componentes: Provider para proveer el estado a los componentes descendientes, y Consumer para acceder a dicho estado.
* Uso de Context en componentes: Los componentes pueden consumir el estado mediante Consumer o el Hook useContext para acceder a los datos proporcionados por Provider.
