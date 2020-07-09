# Tipos de Almacenamiento
* Bigtable
* Cloud Storage
* Cloud SQL
* Cloud Spanner
* Cloud Datastore/Firestore

# Google Cloud Storage
## Caracteristicas
* Es un sistema de base de datos no estructurado (similar Google Drive)
* Es un nuevo esquema de almacenamiento en la nube, robusto, escalable y económico.
* Es un sistema de almacenamiento de archivos en la nube (ej. backup).
* Puedes elegir tu esquema de pagos.
* Acceso mediante API
* Permite manejo de versiones
* Permite manejo de permisos
* Se maneja mediante buckets 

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
* Base de datos NoSQL desarrollada por Google.
* Escalamiento automático y totalmente administrado
* Incluye cuota gratis diaria
* Acceso mediante APIs, bibliotecas y REStful interface
* Soporta Transacciones ACID
* Sharding y Replicación
* Soporte para múltiples tipos de Datos
* Diseñada para Backend.
* Orientada a la redundancia

## Conceptos
| Concepto | Definición | Equivalente SQL |
|----------|------------|-----------------|
| Entity   | A single object | registro |
| Kind     | A Category of a object | tabla |
| Property | Individual data for an object | columna |
| Key      | UniqueID | PK |

[Documentación](https://cloud.google.com/sql/docs/)

[Connect App Engine Standard](https://cloud.google.com/sql/docs/mysql/connect-app-engine-standard)

### Links
console.cloud.google.com

https://cloud.google.com/datastore/docs/reference/libraries#client-libraries-install-java

https://cloud.google.com/appengine/docs/standard/java/using-cloud-datastore

https://cloud.google.com/storage/