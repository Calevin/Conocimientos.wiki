# Arquitectura Hexagonal


### Regla de dependencia
 El código que viva en cada una de nuestras capas sólo deberá conocer las clases que se ubican en la capa inmediatamente siguiente. Entendemos el orden de las capas desde fuera hacia dentro del círculo: Infraestructura -> Aplicación -> Dominio.

| Infraestructura | Aplication          | Domain      | Infraestructura             |
|-----------------|---------------------|-------------|-----------------------------|
|                 |                     | Services    |                             |
| Controller      | Application Service | Models      |                             |
|                 |                     | Repos (interface) | Implementation para una BD  |
