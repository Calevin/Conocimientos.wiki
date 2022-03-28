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

## Ver ip container
```
podman inspect <ID CONTAINER> | grep "IPAddress"
```
## Ejemplo Nginx 
```
podman run -d --network demo-network --name primer-nginx -p 8080:80  nginx
```
NOTA: Modificar /usr/share/nginx/html para ver el hello world
NOTA: Modificar /etc/nginx/nginx.conf para cambiar la configuracion
NOTA: Recargar conf ```/etc/init.d/nginx reload```
## Ejemplo apache:
```
podman run -d --network demo-network --name primer-apache --expose 80 httpd
```


