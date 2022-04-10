## Shell
Shell: Ejecuta el proceso como hijo del shell
```Dockerfile
FROM ubuntu:trusty
COPY ["loop.sh", "/"]
CMD /loop.sh
```
## Exec
Exec: Ejecuta el comando como principal (RECOMENDABLE)
```Dockerfile
FROM ubuntu:trusty
COPY ["loop.sh", "/"]
CMD ["/loop.sh"]
```

## Señales
Enviar señal SIGTERM al contenedor
```
docker stop looper
```
Enviar señal SIGKILL al contenedor
```
docker kill looper
```