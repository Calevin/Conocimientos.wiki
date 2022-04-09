Los containers en el mismo compose pueden verse y referirse solo por el nombre, tambien comparten la red

Archivo ```docker-compose.yaml```

Ejemplo (my-app es un nombre propio):
```yaml
# Versión del compose file
version: '2.3'
# Servicios que componen nuestra aplicación.
## Un servicio puede estar compuesto por uno o más contenedores.
services:
# nombre del servicio.
  my-app:
    # Imagen a utilizar.
    image: php:7.2-apache
    # Volumen del contenedor.
    #<local path>:<container path> # el directorio "<.>" actual se montará en "/usr/src" en el contenedor.
      - .:/usr/src
    # indica que ficheros debe ignorar
      - /usr/src/node_modules
    volumes: 
      - ${PWD}:/var/www/html
    # Puerto del contenedor expuesto.
    ports:
      - 8000:80
    # Permite pasarle un comando a ejecutar al servicio app.
    command: npx nodemon  index.js
```
 Ejemplo usando un Dockerfile (con build)
```yaml
version: '2.3'
services:
  my-app:
    build:
      context: ${PWD}
      dockerfile: Dockerfile
    ports:
      - 8000:80
```

Para correr los containers:
```
docker-compose up
```
Para ejecutarlo en background (-d = detach):
```
docker-compose up -d
```
Para parar los containers:
```
docker-compose stop
```
Para parar borrar los containers:
```
docker-compose down
```
 Listar
```
docker-compose ps
```
 Ver logs (-f para hacer follow del log)
```
docker-compose logs-f my-app
```
 Ver top
```
docker-compose top
```
### Servicios
Servicios son las apps que tenemos

## Variables de entorno
```yaml
version: '2.3'
services:
  my-app:
    build:
      context: ${PWD}
      dockerfile: Dockerfile
    enviroment:
      - MYSQL_HOST=mysql
      - MYSQL_USER=root
      - MYSQL_PASS=rootpass
```

## Dependencias
 No se va a crear el la primer app hasta resolver la dependencia indicada con ```depends_on```
```yaml
    depends_on:
      - my-db

    my-db:
      image: mysql:5.7
      enviroment:
        - MYSQL_ROOT_PASS=rootpass
```

## Redes
 Se puede usar mas de una red en el mismo compose, hay que asignarlo con ```networks```
```yaml
    my-db:
      image: mysql:5.7
      enviroment:
        - MYSQL_ROOT_PASS=rootpass
      volumes:
        - ${PWD}/migratios:/docker-entrypoint-initdb.d
      networks:
        - my_net

networks:
  my_net:
  other_net:
```

## Override
 Se puede sobre escribir el docker compose
```
$ touch docker-compose.override.yml 
```
Lo siguiente agregaría una variable de entorno
```
version: "3.8"
services:
  my-app:
    build: .
    environment:
      NUEVA_VARIABLE: "Nueva variable"
```
Se puede tener varios override. Ejemplo:

* docker-compose.override.yml para development
* docker-compose.staging.yml para staging
* docker-compose.production.yml para production

Para correr, ejemplo en staging:
```
docker-compose \
	-f docker-compose.yml \
	-f docker-compose.staging.yml \
	up
```
Para producción:
```
docker-compose \
	-f docker-compose.yml \
	-f docker-compose.production.yml \
	up
```
VER: [Making sense of Docker Compose overrides](https://medium.com/it-dead-inside/making-sense-of-docker-compose-overrides-efb757460d64)

