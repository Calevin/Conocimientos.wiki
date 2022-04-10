## Shell
Shell: Ejecuta el proceso como hijo del shell
```Dockerfile
FROM ubuntu:trusty
COPY ["loop.sh", "/"]
CMD /loop.sh
```
## Exec
Exec: Ejecuta el comando como principal
```Dockerfile
FROM ubuntu:trusty
COPY ["loop.sh", "/"]
CMD ["/loop.sh"]
```