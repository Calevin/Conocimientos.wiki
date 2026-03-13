## Diferencias
* Servicios de Aplicación: Son los puntos de entrada a nuestra aplicación y representan de forma atómica un caso de uso de nuestro sistema
* Servicios de dominio: Los servicios de domino representan una agrupación de lógica de negocio que podremos reutilizar desde múltiples Servicios de Aplicación (Ej. un finder)

## Diferencias entre usar Servicios de Dominio y de Infraestructura desde Aplicación
### Servicio de Aplicación -> Servicio de Infraestructura

Cuando interaccionamos con un servicio de infraestructura desde uno de aplicación hacemos uso del Principio de Inversión de Dependencias.
El Servicio de Aplicación recibe por constructor el colaborador de infraestructura que, para evitar acoplamiento, lo hace a través de una interface de dominio. Por lo tanto **TIENEN UNA INTERFACE**

### Servicio de Aplicación -> Servicio de Dominio
Los servicios de dominio, por definición, sólo contendrán lógica de negocio. Con lo cuál, **NO** necesitaremos desacoplarnos de ellos como sí necesitábamos desacoplarnos de los servicios de infraestructura. La capa de infraestructura **VE** la capa de dominio. Por lo tanto **NO TIENEN UNA INTERFACE**