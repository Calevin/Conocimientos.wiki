# Arquitectura Hexagonal

### Dominio
 Conceptos que están en nuestro contexto (Usuario, Producto, Carrito, etc), y **reglas de negocio que vienen determinadas en exclusiva por nosotros** (servicios de dominio)

### Aplicacion
 La capa de aplicación es **donde viven los casos de uso** de nuestra aplicación (registrar usuario, publicar producto, añadir producto al carrito, etc).

### Infraestructura 
 Código que cambia en función de decisiones externas. En esta capa vivirán las implementaciones de las interfaces que definiremos a nivel de dominio. Es decir, nos apoyaremos en el DIP de SOLID para poder desacoplarnos de las dependencias externas.

### Regla de dependencia
 El código que viva en cada una de nuestras capas sólo deberá conocer las clases que se ubican en la capa inmediatamente siguiente. Entendemos el orden de las capas desde fuera hacia dentro del círculo: Infraestructura -> Aplicación -> Dominio.

| Infraestructura | Aplication          | Domain      | Infraestructura             |
|-----------------|---------------------|-------------|-----------------------------|
|                 |                     | Services    |                             |
| Controller      | Application Service | Models      |                             |
|                 |                     | Repos (interface) | Implementation para una BD  |


 Esto permite cambiar 