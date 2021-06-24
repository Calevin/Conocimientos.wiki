# Google App Engine (GAE)
### **Problemas del modelo tradicional**
* Elementos a gestionar: Hardware, SO, Servidor, BD, seguridad, actualizaciones...
* Escalabilidad
* Velocidad de entrega

### **Ventajas de GAE**
 Enfocate en la aplicación y no en la infraestructura. (PaaS)

* Fácil: No es necesario conocimientos avanzados.
* Escalable: Crecimiento configurable
* Alto rendimiento/disponibilidad: 24/7
* Económico: Se paga según el uso.
* Simple:

## App Engine Standard vs App Engine Flexible
### **Google App Engine Standard**
 
Funciona con contenedores con runtimes especificos, los cuales soportan: [lenguajes](https://cloud.google.com/appengine/docs/standard/) Python, Java, Ruby, PHP, GO y Node.js.

Caracteristicas:
* Runtimes Especificos
* Autoescalamiento
* Cuota gratuita
* Precio basado en uso 

Restricciones: 
* No se pueden hacer escrituras al filesystem (ej: variable de entorno)
* Las peticiones no pueden tardar mas de 60 segundos
* El uso de software de terceros es limitado.

_**¿Cuándo deberías usar GAE Standard?**_

* Desarrollo desde cero.
* Si se Busca la mayor economía posible.
* Si el proyecto tiene picos de tráfico repentinos

### **Google App Engine Flexible**
Caracteristicas:
* Runtimes personalizados para Python, Java, Go, Node.js, Ruby, PHP y .Net
* Precio basado en use de computo
* Acceso pos SSH.
* Escritura sobre el disco.
* Puedes usar librerías de terceros.
* Despliegues sobre Docker.

_**¿Cuándo usar Flexible?**_

* Requieres acceder a recursos del Sistema Operativo.
* Usas librerías de terceros.
* Si se busca mayor control sobre la configuración

### **Servicios de App Engine**
* Servicios, aquitectura orientada a microservicios.
* Versiones, varias versiones de tu aplicación que puedes usar como quieras.
* Maquinas virtuales.
* Memcache, base de datos volatil de tipo llave/valor. Puede acceder mediante APIs.
* Mail
* Blobstore, para almacenamiento de elementos de gran tamaño.
* Busqueda sobre informacion indexada

### **Herramientas**
#### Cloud SDK 
Interfaz de línea de comandos para el uso de productos y servicios en GCP. Incluye un servidor web que simula los servicios de App Engine y se puede correr en una máquina local

localhost:8000 para ver consola web

#### Cloud Shell
Línea de comandos basada en el navegador

### **Manejo de versiones en App Engine**

 Sirve para migrar tráfico a las nuevas versiones de tu aplicación, tambien sirve para dividir el tráfico entre dos o más versiones de tu aplicación.

 Ver [A/B Testing](https://www.inboundcycle.com/blog-de-inbound-marketing/que-es-el-testing-ab)

 En la pestaña Versions se puede splitear el trafico, seleccionado % para cada version.

 ### **Dominios personalizados y certificados SSL**
 Ventajas dominio .app
 * Más seguro
 * Obtener un dominio más memorables
 * Una mnaera más rapida de que se encuentre nuestro sitio

#### certificados SSL
 1. App Engine -> Settings -> Custom domains -> Add domain
 2. Configurar en el proveedor de dominio (por ejemplo google domain's y Let's Encrypt)

Ejemplo con Let's Encrypt
1. Clonar proyecto desde git
2. Ejecutar (via Cloud Sheel) /letsencrypt-auto -a manual certonly
3. Let's Encrypt pide poner un archivo en una ruta especifica para validar

### Tipos de instancias en App Engine
* **Tipo residente**: Corren todo el tiempo y no se apagan para garantizar el rendimiento de la
aplicación. Tendrás siempre el mejor rendimiento pero los costos son mas altos.

* **Tipo dinámico**: Mas elástica, se prenden y apagan máquinas de acuerdo con la necesidad
del negocio. El prender y apagar las maquinas te ayuda a reducir los costos pero puede afectar el
performance del sistema.

### Escalamiento de Instancias

* Escalamiento Manual. Este tipo de escalamiento utiliza instancias de tipo residente.

* Escalamiento básico: Este tipo de escalamiento utiliza instancias de tipo dinámico.

* Escalamiento automático, usa ambos tipos de instancias, le puedes configurar n instancias
de tipo residente, pero si tu aplicación requiere mas demanda puede crecer de manera
dinámica. Estas maquinas se van a apagar hasta el número mínimo n que definiste.

**La configuración de escalamiento se realiza en el archivo app.yaml**

### Cloud Tasks
Es una caraterística de App Engine que nos permite manejar tarea en segundo plano.

Tipos de colas de tareas:

* **Push**: Tareas que trabajan para recibir inputs. Tienen un limite (10 min). Garantizan la ejecución de la tarea.

* **Pull**: Reaccionan cuando otra actividad se ejecuta. Tienen un número finito de intentos para correr la tarea.

 Se configuran en el archivo queue.yaml o mediante Cloud Tasks API [comparación](https://cloud.google.com/tasks/docs/queue-yaml)

[Revisar](https://cloud.google.com/tasks/)

### Tareas programadas (CRON)

* Tareas lanzadas automáticamente por GAE
* Se puede agendar la ejecución  en una fecha específica o en intervalos regulares
* Son invocadas mediante una petición GET HTTP
* Tienen un tiempo límite de 10 minutos para su ejecución

Se configura mediante el archivo cron.yaml.

```

```
[Documentación con Java 11](https://cloud.google.com/appengine/docs/standard/java11/scheduling-jobs-with-cron-yaml)

[The right way of implementing Cron and Task Queues on Google App Engine](https://www.igorkromin.net/index.php/2018/03/22/the-right-way-of-implementing-cron-and-task-queues-on-google-app-engine/)

[Supported Time Zone Values](https://cloud.google.com/dataprep/docs/html/Supported-Time-Zone-Values_66194188?hl=es-419)

### Cloud Endpoints

* Herramientas en backedn para generar APIs RESTful
* Generación dinámica de cliente en JS, iOS o Android
* Autenticación, serialización de datos, API Explorer
* Alta escalabilidad y disponibilidad

[Google APIs Explorer](https://developers.google.com/apis-explorer/)

### Google Cloud Security Scanner
Dashboard -> Scurity Scan

* identica vulnerabilidades
* Ejecuta todas las posibles entradas que pueda tener un usuario

#### Cosas que busca el scanner:
* XSS Cross site scripting. Inserción de código JS.
* Flash injection.
* Contenido mixto (HTTP o HTTPS).
* Borrar contraseñas de texto
* Uso de librerías de JS que sean inseguras u obsoletas.

#### Recomendaciones para un escaneo seguro

* Corre el escaneo en un entorno de pruebas.
* Usa una cuenta de pruebas
* Bloquea elementos individuales de UI.
* Realiza respaldo de tus datos
* Excluye URLs


Cloud Security Scanner actualmente solo es compatible con el entorno estándar de App Engine y las instancias de Compute Engine. Todavía no está habilitado para el entorno flexible de App Engine u otros recursos de Google Cloud Platform (GCP)


### Reglas de Firewall
Dashboard -> Firewall Rules

Una característica clave de seguridad para los desarrolladores de aplicaciones y los administradores es permitir o rechazar solicitudes entrantes basadas en direcciones IP de origen. Esta capacidad puede ayudarlo a realizar pruebas de producción sin exponer su aplicación al mundo, bloquear el acceso a su aplicación desde ubicaciones geográficas específicas o bloquear solicitudes de un usuario malintencionado.

Cuando el firewall de App Engine recibe una solicitud que ha configurado para ser denegada, devuelve una respuesta Prohibida HTTP 403 sin siquiera golpear su aplicación. Si su aplicación está inactiva, esto evita que las nuevas instancias se activen y, si está recibiendo mucho tráfico, la solicitud denegada no se agregará a su carga ni le costará dinero.

El firewall de App Engine le permite controlar el acceso a su aplicación App Engine a través de un conjunto de reglas que pueden permitir o denegar solicitudes de los rangos especificados de direcciones IP. No se cobre por el tráfico o ancho de banda bloqueado por el firewall

Un firewall proporciona un control de acceso independiente de la identidad para su aplicación de App Engine. El firewall de App Engine le permite definir hasta 1000 reglas individuales que permiten o restringen un rango de direcciones IP y subredes.

Para configurar un firewall, necesita definir reglas que especifiquen un valor de prioridad, el rango de direcciones IP para permitir o denegar, y una descripción opcional.

* Permite o restringe trafico de redes especificas
* Permite el trafico solo de servicios específicos
* Bloquea direcciones IP abusivas 

### Identity Access Proxy
Security -> Aware proxy: Administra el acceso a la app y recursos, a nivel de cuentas

#### ¿Cómo funciona Cloud IAP?
Cuando una aplicación o recurso está protegido por Cloud IAP, solo se puede acceder a través del proxy por miembros (usuarios) que tienen la función correcta de Identidad de nube y Administración de acceso (Cloud IAM). Cuando otorga a un usuario acceso a una aplicación o recurso mediante Cloud IAP, están sujetos a los controles de acceso detallados implementados por el producto en uso sin requerir una VPN. Cuando un usuario intenta acceder a un recurso protegido por Cloud IAP, Cloud IAP realiza comprobaciones de autenticación y autorización.


### Cloud Source Repositories
 Manejo de repositorios alojados en Google Cloud Platform
* Se puede sincronizar con repositorios git de Github, etc


### Fuentes
[Documentación de Google App Engine](https://cloud.google.com/appengine/docs/)

[app.yaml Configuration File](https://cloud.google.com/appengine/docs/flexible/nodejs/reference/app-yaml)

[Arquitectura de microservicios en Google App Engine](https://cloud.google.com/appengine/docs/standard/java/microservices-on-app-engine#service_isolation)

[Securing GAE env variables](https://stackoverflow.com/questions/54544530/securing-gae-env-variables-by-using-gsutil-builder-to-source-app-yaml-during-bui)

[Securely storing environment variables in GAE with app.yaml](https://stackoverflow.com/questions/22669528/securely-storing-environment-variables-in-gae-with-app-yaml)

[Casos de uso](https://cloud.google.com/appengine/#section-5)