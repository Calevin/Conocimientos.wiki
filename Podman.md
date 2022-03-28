## listar containers
```
podman container ls -a
```

## Modo interactivo (bash) a un container
```
podman exec -it <NAME> /bin/bash
```

## Ejemplo apache:
```
podman run -d --name primer-apache -p 8080:80 httpd
```

## Ejemplo Nginx 
```
podman run -d --name primer-nginx -p 8080:80  nginx
```