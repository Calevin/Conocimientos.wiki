## Ventajas del Patrón Data Mapper
* Convertir o traducir dos objetos que pueden hacer una misma labor
* No exponer directamente la base datos mediante la API
* Esto garantiza que ningún agente externo visualice el diseño de la base de datos
* Desacoplar la API de una base de datos puntual
* En el caso que se desee integrar una nueva base de datos con otros campos, pero que sea para el mismo proyecto, no es necesario cambiar todo el código, simplemente se crea otro traductor que sirva para traducir la nueva tabla al dominio
* Evita tener campos innecesarios en la API
* Evitar mezclar idiomas en el dominio

## Links
[MapStruct ](https://mapstruct.org/)

[Configure Eclipse in order to build MapStruct in Java projects](https://manios.org/2017/08/09/configure-eclipse-in-order-to-build-mapstruct-in-java-projects)