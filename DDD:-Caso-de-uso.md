# DDD
## Caso de uso
### Alta de usuario:

* StudentPutController (INFRA): Request, el punto donde se conoce (y acopla) con el protocolo de comunicacion con el cliente, ej: API HTTP. INFRA conoce la capa de APP, tiene el Services...
* StudentSingUpper (APP): App Services, es un caso de uso, va en la capa de APP
* StudentFinder (DOMAIN): Servicio de dominio: Buscar el usuario a ver si ya existe
* Student (DOMAIN): Entidad
* StudentRepository (DOMAIN): Donde se guardara
* InMemoryStudentRepositoty (INFRA): Implementa el StudentRepository