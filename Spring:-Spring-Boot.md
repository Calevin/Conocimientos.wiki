# Spring
## Ejecutar
### Maven
```
$ mvn spring-boot:run
```
### Crear jar ejecutable
 Estará completamente autocontenido
```
$ mvn package
```
### Para ejecutar el jar
```
$ java -jar myproject-0.0.1-SNAPSHOT.jar
```
## POM jerárquico
 El pom.xml de nuestros proyectos se basa en otro.
* https://github.com/spring-projects/springboot/blob/master/spring-boot-project/spring-bootstarters/spring-boot-starter-parent/pom.xml
* Incluye los elementos más comunes a cualquier proyecto.  

## STARTER
* Descriptores de dependencia fáciles de usar.
* Ventanilla única para agregar a un proyecto las tecnologías de Spring y otras relacionadas.
* Nos libera de añadir dependencias concreta una a una. 