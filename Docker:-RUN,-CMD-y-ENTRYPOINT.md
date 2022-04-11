## RUN

El comando RUN se ejecuta cuando se está construyendo una imagen personalizada para realizar una acción, **creando una capa nueva.**

Formato 1: Cuando se ejecuta con esta sintaxis se pasa como parámetro a la Shell del sistema.
```Dockerfile
RUN <COMANDO>
```

Formato 2: Con esta forma no se invoca a la Shell del sistema por defecto, sino que se permite ejecutar programas que la imagen contenga. 
```Dockerfile
RUN ["<ejecutable>", "<parametro1>",...]
```

## CMD
Este comando se encarga de pasar valores por defecto a un contenedor. Entre estos valores se pueden pasar ejecutables (no tiene valor por defecto). Este comando tiene tres posibles formas de pasar los parámetros:

Formato 1: (más recomendable)
```Dockerfile
CMD ["<ejecutable>", "<parametro1>", "<parametro2>",...]
```
Formato 2: se utiliza para pasar parámetros al comando EntryPoint.
```Dockerfile
CMD ["<parametro1>", "<parametro2>", ...]
```
comando se ejecuta en la Shell con los parámetros establecidos
```Dockerfile
CMD <COMANDO> <parametro1> <parametro2>
```

**A diferencia del comando RUN, los comandos que se pasen por medio de este método se ejecutan una vez que el contenedor se ha inicializado, mientras que RUN se utiliza para crear la imagen de un contenedor.**

## ENTRYPOINT
 Siempre que se ejecuta una imagen (```run <IMAGE>```) se ejecuta el ENTRYPOINT

 Por defecto es:
```Dockerfile
ENTRYPOINT ["/bin/bash", "-c"]
```
 Se puede sobrescribir para, por ejemplo, se quiere levantar un servidor web, una base de datos, etc. 

Sintaxis:

Formato 1: (más recomendable)
```Dockerfile
ENTRYPOINT ["<COMANDO>", "<parametro1>", "<parametro2>", ...]
```

Formato 2: El comando se ejecuta en la Shell del contenedor.
```Dockerfile
ENTRYPOINT <COMANDO> <parametro1> <parametro2>
```

**el comando CMD se puede utilizar para pasar parámetros al comando ENRYPOINT. Una posible forma de realizarlo es:**
```Dockerfile
ENTRYPOINT ["Powershell", "Get-Services"]

CMD ["MySql"]
```
En el ejemplo, se está invocando al comando Get-Services para recuperar información de los servicios Windows y como en el comando CMD se está indicando el servicio en concreto del que se quiere recuperar la información que en este caso es del servicio Windows de MySql.

Nota: cuando los comandos o parámetros son pasados entre corchetes siempre van entre comillas. Esto es porque el comando correspondiente lo interpreta como una cadena JSON.

## Ejemplo
```Dockerfile
FROM ubuntu:trusty
ENTRYPOINT ["/bin/ping", "-c", "3"]
CMD ["localhost"]
```

Buildeo y le pongo de nombre imagen_ping
```
docker build -t imagen_ping .
```

Corro la imagen, se ejecutara ENTRYPOINT y recibirá como parámetro lo indicado en CMD
```
docker run --name pinger_sin_parametro imagen_ping
```

Corro la imagen, se ejecutara ENTRYPOINT, se "sobrescribe" CMD y se envía "google.com" como parámetro al ENTRYPOINT 
```
docker run --name pinger_con_parametro imagen_ping google.com
```

## FUENTE
https://dockertips.com/comandos-run-cmd-y-entrypoint-en-el-dockerfile
