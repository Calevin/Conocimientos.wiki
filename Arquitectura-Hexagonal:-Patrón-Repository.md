### Patrón Repository

* Querys: Devuelve entidad ya formadas
* Save/Update: Recibe entidades ya formadas y la transforma a lo que espera la base
* No lanza excepciones porque las excepciones deberían ser del dominio, si no encuentro algo devuelvo null, optional, etc... La excepción debería ser no poder conectarse a la base...

### Alternativas
* Active Record: Los modelos (entidades) tienen los métodos para persistirse (Ej: ```User.create(name: "David")```).