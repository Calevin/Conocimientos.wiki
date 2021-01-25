# Spring Session

## HTTP
* HTTP es un protocolo...
* Sin estados
* Cuando realiza una petición, no puede recordar nada de lo anterior.
* Necesita un mecanismo auxiliar para que un dato sobreviva más allá de una petición (sesiones). 

## HTTPSESSION
* Interfaz que ofrece Java EE
* Es un Map en el que se almacenan pares clave - objeto.
* Cuando creamos una sesión, se envía una cookie, que el navegador mantiene y reenvía en todas las peticiones siguientes.
(JSESSIONID).
* La sesión es individual: cada usuario tiene la suya; los datos no se comparten entre sesiones. 

## Uso de HTTPSESSION con Spring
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

## Spring Session Data Redis
### ¿Qué es redis?
* Motor de base de datos NoSQL en memoria.
* Almacenamiento de hashes (key/value)
* Implementada en C. Redis Lab (BSD License)
* Almacenamiento de sesiones, caché, …
* Rendimiento extremo comparado con otros SGBD.
* Replicación master/slave en árbol. 

 