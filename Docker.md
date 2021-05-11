## Que es Docker?
Docker es una "friendly" API a contenedores: un proceso aislado del resto de los procesos de la máquina gracias a correr sobre su propio sistema de ficheros, su propio espacio de usuarios y procesos, sus propias interfaces de red... es por ello que a veces se dice que un contenedor es una máquina virtual ligera 

* Virtualización a nivel de S.O
* Aislamiento de recursos a nivel de Kernel: cgroups/namespaces
* Flexibilidad y portabilidad
* Enfocado a sistemas altamente distribuidos
* Docker es open source
* "Build, Ship and Run, any app, anywhere": Portabilidad/Inmutabilidad/Ligero

## Problemáticas del desarrollo de software
"Docker te permite construir, distribuir y ejecutar cualquier aplicación en cualquier lado."
### 1. Problemas al construir 
* Entorno de desarrollo (paquetes)
* Dependencias (Frameworks, bibliotecas)
* Versiones de entornos de ejecución (runtime, versión Node)
* Equivalencia de entornos de desarrollo (compartir el código)
* Equivalencia con entornos productivos (pasar a producción)
* Servicios externos (integración con otros servicios ejem: base de datos)

### 2. Problemas al distribuir 
* Output de build heterogeo (múltiples compilaciones)
* Acceso a servidores productivos (No tenemos acceso al servidor)
* Ejecución nativa vs virtualizada
* Entornos Serverless

### 3. Problemas al ejecutar
* Dependencia de aplicación (paquetes, runtime)
* Compatibilidad con el entorno productivo (sistema operativo poco amigable con la solución)
* Disponibilidad de servicios externos (Acceso a los servicios externos)
* Recursos de hardware (Capacidad de ejecución - Menos memoria, procesador más debil)

## Ventajas de los contenedores
* Flexibles
* Livianos
* Portables
* Bajo acoplamiento
* Escalables
* Seguros

## Docker engine
Docker-engine es la aplicación cliente-servidor y tiene 3 componentes:
* Demonio Docker
* Una REST API que nos permite comunicarnos con el demonio Docker
* Una interfaz de línea de comandos (CLI) con la que utilizamos el servicio (comando docker)

## Docker registry
* El registro de Docker es un servicio que permite almacenar imágenes
* Pueden ser públicos o privados
* Registro oficial de Docker: https://hub.docker.com/

## Imágenes y Contenedores
### Imágenes
* Plantilla de solo lectura
* Sistema de ficheros y parámetros listos para ejecutar
* Basadas en sistemas operativos Linux

### Contenedores
* Es una agrupación de procesos
* Ejecuta sus procesos de forma nativa en Linux (es una entidad lógica)
* No tienen forma de consumir más recursos que los que se les permite.
* Los procesos adentro de un contenedor este aislados del resto del sistema
* Instancia de una imagen
* Es un directorio dentro del sistema, similar a los “jail root”
* Pueden ser ejecutados, reiniciados, parados...

## Gestión de Imágenes
 Listar imagenes:
```
$ docker images
```
 Ver historial de cambios de una imagen
```
$ docker history
```
 Ver descripcion detalla de la imagen
```
$ docker inspect
```
 Guardar y cargar imagen
```
$ docker save/load
```
 Borrar imagen
```
$ docker rmi
```
## Gestión de Contenedores
 Nos agregamos al contenedor
```
$ docker attach
```
 Ejecutamos algo en ese contenedor
```
$ docker exec
```
 Ver informacion del contenedor
```
$ docker inspect
```
 Matar contenedor
```
$ docker kill
```
 Ver logs
```
$ docker logs
```
 Pausar
```
$ docker pause/unpause
```
 Definir puerto de exposicion
```
$ docker port
```
 Ver contenedores corriendo 
```
$ docker ps
```
 Renombrar contendor
```
$ docker rename
```
 Iniciar, parar, re-iniciar
```
$ docker start/stop/restart
```
 Borrar contenedor (contenedor debe estar stop)
```
$ docker rm
```
 Ejecuta una instancia
```
$ docker run
```
 Ver status
```
$ docker stats
```
 Ver monitorizacion de los contenedores
```
$ docker top
```
 Actualizar a la ultima versión de la imagen disponible
```
$ docker update
```
## Hola mundo
```
$ docker run ubuntu /bin/echo "Hola mundo"
```

## Construir Imágenes propias
Consta de dos pasos: 
* [Crear y configurar un fichero Dockerfile](https://docs.docker.com/engine/reference/builder/#dockerfile-reference)
* Construir la imagen con el comando docker build

## Uso de Docker Hub
Pasos:
1. Crear repositorio
* Botón Createre pository
* Rellenar nombre ydescripción corta
* Visibilidad Public
* Botón Create

2. Subir imagen al repositorio
* Crear un tag de la imagen
* Login en Docker Hub
* Subir imagen

## Uso de Docker Hub
 Login
```
$ docker login
```
```
$ docker tag
```
```
$ docker push
```
```
$ docker pull
```

---
---
## Ejemplo
```
$ docker container run apline echo hola
```
Docker: Docker cli
Container: Contexto
Run: Comando
Alpine: Imagen
Echo hola: Proceso a ejecutar

## Comandos
```
$ docker -v
// Descargar imagen
$ docker pull alpine
// Ver imagenes
$ docker images
// Ver contenedores
$ docker container -ls a

```

## Dockerfile
---
## Cache
La caché de Docker sirve para que nuestra aplicación se construya más rápidamente al no repetir dos veces las mismas instrucciones.

## Multi Stage
Los Dockerfiles con multi stage builds
Nos permiten separar la imagen de "build", donde generamos nuestra aplicación, de la imagen que finalmente ejecutaremos, haciendo que ocupe menos y sea más segura.

La técnica de multi stage build se caracterizan por tener varias sentencias **FROM**, donde solo la última contará para la imagen final.


 