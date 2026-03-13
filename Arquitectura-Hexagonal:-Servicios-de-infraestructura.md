## Aspectos a tener en cuenta:

1. Las particularidades de cada adaptador/implementación de nuestras interfaces las especificaremos a través de inyección vía constructor. Ejemplos:
* Conexión con base de datos en repositorios
* Sender y credenciales SMTP en servicio de notificación vía email
* Canal y API Key en servicio de notificación vía Slack
* ...
2. Evitaremos el acoplamiento estructural en nuestras interfaces no acoplando los contratos, lógica, o flujo de llamadas a conceptos relacionados con alguna de nuestras implementaciones.
3. Usaremos implementaciones fake de servicios como el de envío de email para ejecutar nuestros tests.