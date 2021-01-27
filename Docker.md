## Que es Docker?
* Virtualización a nivel de S.O
* Aislamiento de recursos a nivel de Kernel: cgroups/namespaces
* Flexibilidad y portabilidad
* Enfocado a sistemas altamente distribuidos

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
 