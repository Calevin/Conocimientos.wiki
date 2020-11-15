# DDD: Shared Kernel
## Reglas para usar Shared Kernel
### No hacer de forma "preventiva" 
 Es importante no poner cosas en el SK pensando que se van a utilizar en varios lugares. La clave es al encontrar algo que se usa en varios lugares moverlo al SK...

### VOs y particularidades
 Aunque tengamos un VO que se usa en varios lugares eso no asegura que no vaya a tener particulares en cada lugar, por lo tanto no es señal de que deba ir en el SK

### Infraestrucutra e instancias
 Que haya cosas de la infra en el SK no significa que tambien se deba compartir las intancias, se puede tener distintas instancias en varios modulos de las misma clase (que esta en el SK), por ejemplo conexion a base de datos, de esa manera si una conexion se cae no se cae en todos lados...
