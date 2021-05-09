```docker-compose.yaml```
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

### Servicios
Servicios son las apps que tenemos