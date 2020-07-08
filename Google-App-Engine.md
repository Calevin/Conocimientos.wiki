# Google App Engine (GAE)
### Problemas del modelo tradicional
* Elementos a gestionar: Hardware, SO, Servidor, BD, seguridad, actualizaciones...
* Escalabilidad
* Velocidad de entrega

### Ventajas de GAE
 Enfocate en la aplicación y no en la infraestructura.

* Fácil: No es necesario conocimientos avanzados.
* Escalable: Crecimiento configurable
* Alto rendimiento/disponibilidad: 24/7
* Económico: Se paga según el uso.
* Simple:

### App Engine Standard vs App Engine Flexible
#### Google App Engine Standard
 
Google App Engine Estándar es el entorno que trabaja Google en sus aplicaciones desde el año 2008. En este ambiente podemos usar diferentes [lenguajes](https://cloud.google.com/appengine/docs/standard/)como Python, Java, Ruby, PHP, GO y Node.js.

Restricciones: no se pueden hacer escrituras al filesystem, las peticiones no pueden tardar mas de 60 segundos y el uso de software de terceros es limitado.

¿Cuándo deberías usar GAE Standard?

* Vas a desarrollar desde cero.
* Buscas la mayor economía posible.
* Tienes picos de tráfico repentinos

#### Google App Engine Flexible
Caracteristicas:
* Acceso pos SSH.
* Escritura sobre el disco.
* Puedes usar librerías de terceros.
* Despliegues sobre Docker.
* ¿Cuándo usar Flexible?

Requieres acceder a recursos del Sistema Operativo.
Usas librerías de terceros.

### Fuentes
[Documentación de Google App Engine](https://cloud.google.com/appengine/docs/)
