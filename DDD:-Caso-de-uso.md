# DDD
## Caso de uso
### Alta de usuario:

* StudentPutController (INFRA): Request
* StudentSingUpper (APP): App Services
* StudentFinder (DOMAIN): Servicio de dominio: Buscar el usuario a ver si ya existe
* Student (DOMAIN): Entidad
* StudentRepository (DOMAIN): Donde se guardara
* InMemoryStudentRepositoty (INFRA): Implementa el StudentRepository