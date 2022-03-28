## listar containers
```
podman container ls -a
```

## Modo interactivo (bash) a un container
```
podman exec -it <NAME> /bin/bash
```

## Ejemplo network
```
podman network create demo-network
```

## Ejemplo Nginx 
```
podman run -d --network demo-network --name primer-nginx -p 8080:80  nginx
```

## Ejemplo apache:
```
podman run -d --network demo-network --name primer-apache --expose 80 httpd
```


