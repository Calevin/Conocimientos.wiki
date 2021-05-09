 Los volúmenes son un elemento de primer nivel en Docker, como las imágenes o containers, por ejemplo tienen un name, tienen un ciclo de vida independiente a los containers.
 Existen 2 tipos:
### Volumen de Datos: 
* Es un directorio especial que crea docker
* Puede estar dentro de uno o mas contenedores 
* Permite tener los datos de forma persistente
* Se puede compartir en varios contenedores 
* Cuando inicializamos un contenedor con un volumen, ese volumen se inicializa. Cuando se crea el container copia los datos desde la imagen.
* No se elimina al eliminar el contenedor

### Contenedor Volumen de Datos:
* Es un container que aloja un volumen de datos, ese container solo cumple esa función 

## Gestión de Volumen de Datos
 Crear volumen 
```
$ docker volume create <nombre>
```
 Otro ejemplo al correr un container ```-v``` (pone un nombre generado, hay que inspeccionar para conseguir ese nombre)
```
$ docker run -it --name vol-test -v /data ubuntu
```
 Inspect permite inspeccionar el container 
```
$ docker volume inspect
```
 Listar volúmenes:
```
$ docker volume ls
```
 Borrar volumen
```
$ docker volume rm
```
 Usar volumen existente
```
$ docker run -it --name vol-test -v existente:/data ubuntu
```
 Usar carpeta local especifica ($PWD = directorio actual)
```
$ docker run -it --name vol-test -v $PWD:/data ubuntu
```