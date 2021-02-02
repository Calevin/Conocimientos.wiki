## 1. Instalación
Comandos
```
docker pull postgres
docker run --name postgresql1 -p 5432:5432 -e POSTGRES_PASSWORD=postgresql -d postgres
```

## 2. Ejecución del contenedor
```
docker start postgresql1
```

## Conexión a través del cliente cli psql
Una vez que el contenedor ha iniciado, podemos ejectuar el cliente psql a través del siguiente comando
```
docker exec -ti postgresql1 psql -U postgres -W postgre
```

## Instalación del cliente gráfico pgAdmin4
Se puede realizar también con Docker, a través de los siguientes comandos
```
docker pull dpage/pgadmin4

docker run --name pgadmin4 -p 5050:80 -e "PGADMIN_DEFAULT_EMAIL=user@domain.com" -e "PGADMIN_DEFAULT_PASSWORD=password" -d page/pgadmin4
```

 Ejecutar
```
docker start pgadmin4
```
URL para navegador: http://localhost:5050.

## NOTA:
Cuando vayamos a crear la conexión con nuestra base de datos, si introducimos localhost como URL no será capaz de conectar, porque entendrá como local el propio contenedor donde se ejecuta el cliente pgAdmin. Si introducimos la IP de nuestro ordenador, podremos conectar con tranquilidad.

### Links
https://openwebinars.net/academia/aprende/api-rest-spring-boot-avanzado/7385/