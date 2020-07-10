# Compute
## Compute Engine (IaaS)
[Documentación](https://cloud.google.com/compute/)

[Comprobar latencia](http://www.gcping.com/)
### Máquinas virtuales
* Personalizables
* Múltiples SO
* Recursos dedicados
* Escalables

### Sistemas Operativos
 Se cuenta con múltiples SO desde las distribuciones gratuitas (Ubuntu o CentOS)  o pagos  (Redhat o Suse), asi tambien Windows Server (2008, 2012, 2016, etc).
 
 Tambien permite subir tu distribución Linux personalizada cumpliendo unos requisitos como una versión mínima del kernel, versión mínima de Python, etc.

## App Engine (PaaS)
* En GAE podemos construir aplicaciones (Web Apps o Backed) concentrandonos en lo que más valor le da a nuestro trabajo (nuevas características, etc)
* Abstracción del SO
* Manejo de escalamiento automatico
* Administrado por Google


 GAE viene en dos sabores: estándar y flexible.

## Kubernetes Engine (punto medio entre Iaas y Paas)
 Permite trabajar con contenedores y Kubernetes Engine es compatible con Docker que es la forma más popular de trabajar con contenedores.
### Ventajas
* Simplifica tus despliegues
* Optimiza recursos
* Escala cuando lo necesites
* Compatible con Docker

[Documentación](https://cloud.google.com/kubernetes-engine/)

## Cloud Functions (Serverless)
Google Cloud Functions es una plataforma completamente serverless donde podrás implementar lógicas de negocio atómicas, es decir funciones que hacen bien su trabajo. Dichas funciones están ahí **esperando a ser ejecutadas ante un evento**. Solo se paga por el tiempo y la cantidad de recursos cada que se ejecute la función. Serverless tiene una capa de abstracción muy grande por lo cual únicamente te centras en tu lógica de negocio y la cantidad de recursos, dejando de lado el servidor.
### Caracteristicas 
* Escribe funciones con JS
* Ejecuta en un sandbox de node.js
* Responde ante eventos predefinidos en GCP
* Compatible con el ecosistema de bibliotecas

### Links
[Conéctate a instancias con métodos avanzados](https://cloud.google.com/compute/docs/instances/connecting-advanced#before-you-begin)