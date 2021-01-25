# Spring Session

## HTTP
* HTTP es un protocolo...
* Sin estados
* Cuando realiza una petición, no puede recordar nada de lo anterior.
* Necesita un mecanismo auxiliar para que un dato sobreviva más allá de una petición (sesiones). 

## HttpSession
* Interfaz que ofrece Java EE
* Es un Map en el que se almacenan pares clave - objeto.
* Cuando creamos una sesión, se envía una cookie, que el navegador mantiene y reenvía en todas las peticiones siguientes.
(JSESSIONID).
* La sesión es individual: cada usuario tiene la suya; los datos no se comparten entre sesiones. 

## Uso de HttpSession con Spring
* Podemos @Autowired el objeto HttpSession en cualquier controlador.
* Podemos pasarlo como argumento de cualquier método en un controlador. 

### Desventajas de httpsession (sin Spring Session)
 Dependemos de la implementación del servidor (contenedor de servlets) sobre el que desplegamos nuestra app.

 Problemas de escalabilidad:
* En un grupo de servidores, podemos sincronizar sesiones entre ellos -> mayor cargo.
* Integración continua: un despliegue de una nueva release provoca pérdida de sesiones. 

## Spring Session
* Integración transparente con HttpSession.
* Independencia de la implementación del servidor de aplicaciones.
* Sesiones en cluster
* Múltiples sesiones en un solo navegador
* Uso en APIs RESTful 

## Spring Session 2.0
 API de Spring que permite el manejo de sesiones en cluster sin estar atado al contenedor de la aplicación.

 Módulos (entre otros):

* Spring Session Core: Funcionalidades principales y comunes.
* Spring Session Data Redis: Almacenamiento de sesiones en Redis.
* Spring Session Data JDBC: Almacenamiento en una base de datos relacional. 

## Spring Session Core
https://spring.io/projects/spring-session-core

## Spring Session Data JDBC

https://spring.io/projects/spring-session-jdbc

https://www.baeldung.com/spring-session-jdbc

## Spring Session Data Redis

https://spring.io/projects/spring-session-data-redis

### ¿Qué es redis?
* Motor de base de datos NoSQL en memoria.
* Almacenamiento de hashes (key/value)
* Implementada en C. Redis Lab (BSD License)
* Almacenamiento de sesiones, caché, …
* Rendimiento extremo comparado con otros SGBD.
* Replicación master/slave en árbol. 

### Dependencias
 Dependencia es de Spring Data (en concreto, específicamente para Redis), el API de Spring que nos permite manejar datos en diferentes orígenes (bases de datos relacionales, NoSQL, …) a través de repositorios.

```xml
<dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

 Esta es la dependencia específica para incluir Spring Session Core y el almacenamiento de sesiones en Redis:
```xml
<dependency>
   <groupId>org.springframework.session</groupId>
   <artifactId>spring-session-data-redis</artifactId>
</dependency>
```

### Redis y Docker
 Descargar, instalar y lanzar Redis
```
$ docker run -d --name myredis -p 6379:6379 redis
```

### Conexión al cliente de Redis
```
$ docker exec -ti myredis bash
$ redis-cli
```

### Configuración
 Gracias a Spring Boot, la configuración se puede hacer vía **application.properties**:
```
spring.session.store-type=redis
```
 Spring Boot se encarga de crear un filtro, SpringSessionRepositoryFilter, encargado dela gestión de los objetos HttpSession. 

Otros aspectos de configuración:
* server.servlet.session.timeout Duración del timeout de una sesión.
* spring.session.redis.flush-mode=on-save Modo de volcado de datos
* spring.session.redis.namespace=spring:session Espacio de nombre usado para las claves 
* spring.redis.host=localhost URL/IP del servidor Redis
* spring.redis.password Contraseña
* spring.redis.port=6379 Puerto del servidor Redis 

### Comprobar funcionamiento
1. Ejecutar la aplicación
2. Loguearse
3. Abrir una consola y ejecutar

```
$ docker exec -ti myredis bash

root@......# redis-cli keys '*' 
```
