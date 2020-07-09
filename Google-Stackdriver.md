## Stackdriver
Es una serie de herramientas que puedes integrar a tus proyectos de GCP para obtener datos de cómo se comportan los diferentes recursos de tu proyecto.

Dichas herramientas se dividen en:
* Monitoring: podrás obtener una métrica de tus recursos.
* Logging: forma eficiente de registrar la actividad dentro de tu proyecto.
* Error reporting: siempre es importante saber cuando algo falla en tu plataforma.
* Trace
* Debugger: ¿alguna vez tu código no hace lo que esperas y no hay ningún error? En estos casos el debugger es una gran herramienta.
* Profiler: útil para verificar si tu código genera algún cuello de botella.

### Stackdriver Debugger
StackDrive->Debug

 Herramientas que nos permiten hacer la revisión y analisis de código en la nube, en producción.
* Permite verificar el estado de la app
* Permite usar breakpoints
* Soporte para IDEs
* Configuración secilla
* Se puede usar con Cloud Source Repositories o con Github, Gitlab, etc

### Error Reporting
 Cuenta, analiza y recopila los bloqueos de los servicios de nube en ejecución. Los resultados se muestran en una interfaz centralizada de administración de errores que permite filtrarlos y ordenarlos. Una vista dedicada muestra los detalles de los errores: un gráfico de tiempo, casos, cantidad de usuarios afectados, fechas de primer y último caso y un seguimiento de pila de excepciones limpio. Acepta recibir alertas móviles y por correo electrónico de los errores nuevos. 


* Servicio que nos permite analizar la cantidad de errores que tenemos en tiempo real. 
* Hace agrupamiento de errores.
* Permite filtrar de manera sencilla.
* Muestra detalles específicos. 
* Facilita el seguimiento a errores.

### Logging
 Incluye almacenamiento para registros, una interfaz de usuario llamada Logs Viewer y una API para administrar registros de manera programática.  

 Permite leer y escribir entradas de registro, buscar y filtrar sus registros, exportar sus registros y crear métricas basadas en registros.

* Genera alertas. 
* Permite hacer búsquedas detalladas.
* Almacena registros por hasta 90 días.
* Se integra con los servicios de Google Cloud Platform.

### Traces
Es un sistema de rastreo que te permite revisar la latencia de tus aplicaciones. 

Trace se habilita automáticamente para todas las aplicaciones que se ejecutan en el entorno estándar de App Engine. Para las aplicaciones que se ejecutan en una VM o un contenedor, incluidas las instancias de VM de Compute Engine y el entorno flexible de App Engine, y contenedores en Kubernetes Engine debe hacerse la correspondiente configuración.

* Puedes hacer seguimiento de como se están propagando las solicitudes. 
* Permite detectar cuellos de botella.
* Detecta problemas.
* Hace evaluación de rendimiento.
* Se integra con los servicios de Google Cloud Platform.
* Permite crear reportes 
* Permite análisis en tiempo real

### Fuentes
https://cloud.google.com/products/operations

https://cloud.google.com/debugger

https://codelabs.developers.google.com/codelabs/cloud-stackdriver-debug/index.html?index=..%2F..index#0