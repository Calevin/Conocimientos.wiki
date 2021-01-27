Docker por defecto crea 3 tipos de redes:
* bridge (driver bridge). (por defecto)
* host (driver overlay): Para enlazar contenedores
* none: Para aislar (sin red)
```
# docker network ls
NETWORK ID   NAME   DRIVER SCOPE
9d688c53db45 bridge bridge local
5c6b99ae6e48 host   host   local
c3b736da78c3 none   null   local
```