# Google Cloud Platform

**[Nivel gratuito de Google Cloud](https://cloud.google.com/free/docs/gcp-free-tier)**

## ¿Que es la nube?
* Son servicios compartidos públicamente en lugar de crear una infraestructura propia.
* Servicios de Cómputo ofrecidos por un Proveedor y pueden ser consumidos por cualquier usuario.
* Incluye: Storage, Processing, Memory, Network

_Ejemplo: el servicio de luz_

## Caracteristicas de una nube

* **Autoservicio:** El usuario de la nube puede autogestionarse.
* **Amplio Acceso de Conectividad:** La capacidad de servicios es accesible desde cualquier parte del mundo sin penalización.
* **Recursos compartidos:** Todos los recursos son compartidos (procesamiento, almacenamiento, conectividad).
* **Elasticidad rápida:** Capacidad de poder crecer/decrecer la capacidad de cómputos, de manera instantanea.
* **Servicio Medible:** Todos los servicios son medibles, el costo depende de estas métricas.

## Beneficios de la nube
* Solo preocuparse por el uso y no la administración (Serverless)
* Posibilidad de computo "sin limites"
* Prototipos tecnologicos sin riesgo (no se compra hardware)
* Permite enfocarte a tu negocio, no a la tecnologia.

## ¿Por qué usar GCP?
* Servicios instantáneos: Acceso a los recursos desde cualquier parte del mundo con solo un clic.
* Conectividad global: Google cuenta con una gran red de fibra óptica. Cuenta con más de 100 puntos de presencia en el mundo para ofrecernos velocidad y almacenar datos de manera local.
* Sustentabilidad: Google ha tenido presente y ha hecho innovaciones importantes en los consumos de energía, en la huella de carbono que puede generar un Datacenter
* Estándares abiertos: 100% basada en estándares abiertos, significa que no cuenta con tecnologías ni lenguajes propietarios.
* Flexibilidad de cobro: el cobro es por segundo pero cuenta con descuentos por uso sostenido.
* Amplitud de servicios: Google cuenta con bastantes servicios.

### Servicios
#### Compute
* Compute Engine: Maquinas virtuales
* Kubernetes Engine: Uso de contenedores
* App Engine: Motor de ejecucción (Severless)
* Cloud Functions: Codigo que se ejecuta bajo ciertas actividades/eventos (Severless)

#### Storage
* Big table: 
* Cloud Storage: Archivos
* Cloud SQL: 
* Cloud Spinner:
* Cloud Datastore:

#### Big Data
* BigQuery: 
* Pub/Sub: Basados en eventos
* Dataflow: Intercambio de datos entre apps
* Dataproc: Permite analizar datos y disparar procesamiento
* Datalab: Analisis de datos y procesamiento (frontend)

#### Machine Learning
* Natural Language API
* Vision API
* Machine learning
* Speech API
* Translate API


[Overview](https://cloud.google.com/docs/overview/)

## ¿Como se organizan/administran?
### Estructura básica: Proyecto
 Los proyectos poseen:
 * Nombre (solo informativo)
 * Project ID (unico, no se puede cambiar)
 * Project number (unico, no se puede cambiar, se asigna automaticamente)

 Los proyectos sirven para delimitar servicios (responsabilidades)

### Integraciónes con proyectos
 GCP Disponibiliza las siguientes features:
* Plugins para integrarlos con IDEs
* El GC SDK.
* El cloud shell y un editor integrado al browser.
* Servicios REST
* Bibliotecas para distintos lenguajes
* Apps mobiles

### Agrupacion y gestion de recursos 
 Mediante roles:

| Rol    | Permisos          |
|:------:|-------------------|
| Viewer | Acceso de lectura |
| Editor | Despliegue, Configuracion + Viewer |
| Owner  | Administra miebros, gestiona proyectos + Editor |

Opcion: "IAM y administracion" para añadir miembros y dar accesos

## 

## Free tier
* 300 USD/12 Meses
* Capa gratuita por componente
* Sin contratos o pagos adelantado

#### Cuotas:
* GAE: 28 instancias por hora. 5Gb Cloud Storage
* GCE: f1-micro instance por mes. 30 Gb por mes de HDD
* Cloud Storage: 5Gb por mes (regional storage)
* BigQuery: 1TB querys por mes. 10 GB Storage

[VER](https://cloud.google.com/free/)

### Links
[Comprobar latencia](http://www.gcping.com/)

[Fundamentos PDF](https://static.platzi.com/media/public/uploads/platzislides_eaee3abd-297b-47b0-9b6f-ed7e8a9cd5ba.pdf)