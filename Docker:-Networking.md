Docker por defecto crea 3 tipos de redes:
* bridge (driver bridge). (por defecto, presente por retrocompatibilidad)
* host (driver overlay): Para enlazar contenedores
* none: Para aislar (sin red)
```
# docker network ls
NETWORK ID   NAME   DRIVER SCOPE
9d688c53db45 bridge bridge local
5c6b99ae6e48 host   host   local
c3b736da78c3 none   null   local
```
## Bridge
La red bridge es una red especial y representa la interfaz
docker0 del host físico
```
# ifconfig
docker0 Link encap:Ethernet direcciónHW 02:42:d1:14:76:c2
```

## Gestión de Networking
 Crear red
```
$ docker network create <NOMBRE RED>
```
 Atachable permite que los contenedores se conecten a la red
```
$ docker network create --atachable <NOMBRE RED>
```
 Conectar/Desconectar
```
$ docker network connect/disconnect <NOMBRE RED> <NOMBRE | ID CONTENEDOR>
```
 Inspeccionar red
```
$ docker network inspect <NOMBRE RED>
```
 Listar redes
```
$ docker network ls
```
 Borrar redes
```
$ docker network rm <NOMBRE RED>
```
## Crear Redes Bridge
Características:
* Aíslan segmentos de red
* Se añaden o quitan contenedores
* Los contenedores se comunican sólo dentro de la red pero no entre redes
* Un container añadido a dos redes se comunica con los miembros de ambas redes
* Un container con varias redes tiene salida externa con la primera red no interna, en orden léxico

### Red Bridge: Links
La Red Bridge es una red especial que permite hacer Link entre contenedores.

Características:
* No es necesario exponer puertos
* Descubre servicios y transfiere información de forma segura
* Importante el uso de nombres
* Utiliza variables de entorno para almacenar datos

## Comandos
 Exponer puerto 80 del contenedor (a puerto aleatorio, se podria ver con cual con ```docker ps```)
```
docker run --rm -it -p 80 php-example
```
 Otro ejemplo
Dockerfile
```
EXPOSE 80
```
 y correr con ```-P``` (p mayus)
```
docker run --rm -it -P php-example
```
 Otro ejemplo definiendo puerto mapeado, poner primer el puerto a mapear y despues el puerto del container (separado por :)
```
docker run --rm -it -p 8000:80 php-example
```
