## Características
Los servicios de domino representan una agrupación de lógica de negocio que podremos reutilizar desde múltiples Servicios de Aplicación.
Por ejemplo un finder, buscar una entidad se utilizara en varios lugares, es un servicio de dominio, ahora un caso donde se usa en la actualización de dicha entidad ese "updater" seria una servicio de aplicación.

Es importante destacar que los servicios de dominio en ningún caso publicarán los eventos de dominio que se puedan producir ni gestinonarán transacciones. Eso se lo dejamos al Application Service que nos invoca para evitar duplicidades ya que es realmente él quién establece la “atomicidad” del caso de uso.