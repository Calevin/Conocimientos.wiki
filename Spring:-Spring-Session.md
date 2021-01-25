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

## Uso de HTTPSESSION con spring
* Podemos @Autowired el objeto HttpSession en cualquier controlador.
* Podemos pasarlo como argumento de cualquier método en un controlador. 

### Desventajas de httpsession
* Dependemos de la implementación del servidor (contenedor de servlets) sobre el que desplegamos nuestra app.
* Problemas de escalabilidad:
1. En un grupo de servidores, podemos sincronizar sesiones entre ellos -> mayor cargo.
2. Integración continua: un despliegue de una nueva release provoca pérdida de sesiones. 

