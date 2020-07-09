* Bigtable
* Cloud Storage
* Cloud SQL
* Cloud Spanner
* Cloud Datastore

* Firestore
* Memorystore
* Data Transfer.


## Cloud SQL
 Un motor de base de datos en el que podemos almacenar y consultar información. 

### Caracteristicas
* Base de datos MySQL y Postgres administradas por Google
* Modelo de precio de pago por uso
* Sin preocuparse por tareas tradicionales de gestión de bases de datos.
* REST API para administración/gestion de las bases de datos
* Integración con App Engine y Compute Engine
* Escalamiento vertical (lectura y escritura)
* Escalamiento horizontal (lectura)
### Casos de uso
#### Cloud SQL + App Engine:
* Cloud SQL puede ser usado con App Engine usando conectores estándar.
#### Cloud SQL + Compute Engine
* Las instancias de Compute Engine pueden autorizarse para acceder a Cloud SQL usando una IP externa.
* Cloud SQL puede configurarse en una zona específica para disminuir latencia con la VM.
#### Cloud SQL + Servicios Externos
* Cloud SQL puede ser usado con aplicaciones y herramientas externas. 
* Se pueden habilitar réplicas de solo lectura. 

## Datastore (ahora Firestore)
* Base de datos NoSQL
* Escalamiento automático y totalmente administrado
* Construido pensando en la redundancia
* Incluye cuota gratis diaria
* Acceso mediante bibliotecas y REStful interface
* Transacciones ACID
* Sharding y Replicación
* Soporte para múltiples tipos de Datos

[Documentación](https://cloud.google.com/sql/docs/)

[Connect App Engine Standard](https://cloud.google.com/sql/docs/mysql/connect-app-engine-standard)