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
podman run -d --network demo-network --name segundo-nginx --hostname segundo_nginx --expose 80 nginx 
```
* Modificar /usr/share/nginx/html para ver el hello world
* Modificar /etc/nginx/nginx.conf para cambiar la configuracion
* Recargar conf ```/etc/init.d/nginx reload```

## Ejemplo apache:
```
podman run -d --network demo-network --name primer-apache --hostname primer_apache --expose 80 httpd
```

## Configuracion proxy
/etc/nginx/conf.d/default.conf
```
upstream myapp1 {
        server 10.89.0.8:80;
        #server 10.89.0.6:80;
}

server {
        listen 80;

        location / {
                proxy_pass http://myapp1;
        }

        location /segundo/ {
                rewrite ^/segundo(.*) / break;
                proxy_pass http://10.89.0.6:80;
        }
}
```

## Generar manifiesto a partir de container
```
podman generate kube primer-nginx > primer-nginx.yaml
```

## Correr manifiesto
```
podman play kube primer-nginx.yaml
```