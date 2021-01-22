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

### EJEMPLO DE STARTER
Si nuestro proyecto va a ser una aplicación web que accede a una base de datos relacional, tan solo tenemos que añadir:
```
 spring-boot-starter-data-jpa
 spring-boot-starter-web
```
Esto añade múltiples ficheros .jar así como diferentes elementos de configuración. 
### AÑADIR STARTERs DURANTE EL DESARROLLO DEL PROYECTO
* Si los queremos añadir más adelante, debe ser directamente en el pom.xml
* Fácilmente localizables en [mvnrepository](https://mvnrepository.com/search?q=spring-boot-starter).

### STARTERs MÁS USUALES
| Nombre    | Descrcipción                        |
|-----------|-------------------------------------|
| web       |  Aplicaciones web, API RESTful, MVC |
| data-jpa  |  Spring Data Jpa con Hibernate      |
| thymeleaf |  Thymeleaf como motor de plantillas |
| test      |  Test con JUnit, Hamcrest y Mockito |
| actuator  |  Funciones de monitorización y  administración para producción |