La arquitectura hexagonal, también conocida como “Puertos y Adaptadores”, se compone de tres capas principales:

### Dominio
 Conceptos que están en nuestro contexto (Usuario, Producto, Carrito, etc), y **reglas de negocio que vienen determinadas en exclusiva por nosotros** (servicios de dominio). Este código cambia en función de decisiones propias (internas), cambia el negocio cambia esta capa.
Ejemplo: 
* User
* UserServices
* UserRepository (interface)

### Aplicación
 La capa de aplicación es **donde viven los casos de uso** (features) de nuestra aplicación (registrar usuario, publicar producto, añadir producto al carrito, etc). NOTA: Son acciones, que puede _hacer_ nuestra aplicación.
 Señal a mirar: todos los imports deberían ser del dominio (ejemplo interface repository de una entidad).
Ejemplo: 
* RegisterUserService

### Infraestructura 
 En esta capa vivirán las implementaciones de las interfaces que definiremos a nivel de dominio. Es decir, nos apoyaremos en el DIP de SOLID para poder desacoplarnos de las dependencias externas. Este código que cambia en función de decisiones externas, por ejemplo cambia el motor de base de datos, el protocolo web, etc.
Ejemplo: 
* Controllers web
* Implementaciones especificas (MySql, Postgres) de repositorio de base de datos.

### Regla de dependencia
 El código que viva en cada una de nuestras capas sólo deberá conocer las clases que se ubican en la capa inmediatamente siguiente. Entendemos el orden de las capas desde fuera hacia dentro del círculo: Infraestructura -> Aplicación -> Dominio.

| Infraestructura | Aplication          | Domain      | Infraestructura             |
|-----------------|---------------------|-------------|-----------------------------|
|                 |                     | Services    |                             |
| Controller      | Application Service | Models      |                             |
|                 |                     | Repos (interface) | Implementation para una BD  |


### Puertos y adaptadores
 podemos pensar que:

* **Los puertos** son las interfaces definidas en la capa de dominio para desacoplarnos de nuestra infraestructura. Ejemplo: UserRepository
* **Los adaptadores** son las implementaciones posibles de esos puertos. Estas implementaciones traducirán esos contratos definidos en la interfaz a la lógica necesaria a ejecutar en base a un determinado proveedor. Ejemplo: MySqlUserRepository

### Testing
* **Test unitarios:** Capa de Aplicación y Dominio (Por Application Service, la DB se mockea)
* **Test de integración:** Capa de Infraestructura (Por Caso de uso, pero la DB no se mockea)
* **Test de Aceptación:** Todas las capas

Sigue en:
[Patrón Repository](https://github.com/Calevin/Conocimientos/wiki/Arquitectura-Hexagonal:-Patro%CC%81n-Repository)

Links:

[Introducción a DDD y arquitectura hexagonal con un ejemplo de aplicación en Java](https://picodotdev.github.io/blog-bitix/2021/02/introduccion-a-ddd-y-arquitectura-hexagonal-con-un-ejemplo-de-aplicacion-en-java/)
