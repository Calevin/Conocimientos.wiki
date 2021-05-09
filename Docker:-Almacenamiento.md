## Existen 2 tipos:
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
```
$ docker volume create
```
```
$ docker volume inspect
```
```
$ docker volume ls
```
```
$ docker volume rm
```