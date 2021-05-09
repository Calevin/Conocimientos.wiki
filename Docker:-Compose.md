Archivo ```docker-compose.yaml```

Ejemplo:
```yaml
version: '2.3'
services:
  app:
    image: php:7.2-apache
    volumes: 
     - ${PWD}:/var/www/html
    ports:
     - 8000:80
```
Para ejecutarlo:
```
docker-compose up
```

### Servicios
Servicios son las apps que tenemos