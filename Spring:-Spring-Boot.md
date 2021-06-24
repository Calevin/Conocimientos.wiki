## Características principales
* Es un proyecto independiente.
* Incrustado en Tomcat, Jetty o Undertow.
* Proporción de dependencias (lo necesario)
* Sin generación de XML.
* Métricas de salud del aplicativo.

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
https://docs.spring.io/spring-boot/docs/2.0.x/reference/html/using-boot-build-systems.html#using-boot-starter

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

## ESTRUCTURA DEL CÓDIGO CON SPRING BOOT
* Spring Boot no nos obliga estructurar el código de una forma específica
* Sí podemos seguir una serie de buenas prácticas. 
### UBICACIÓN DE LA CLASE MAIN
* Será habitual que tengamos una clase principal, anotada con @SpringBootApplication.
* Esta clase debería estar en el paquete raíz, ya que delimita el paquete (y subpaquetes) donde se escaneará automáticamente para buscar componentes. 
* Si la clase Application está anotada con @SpringBootApplication, y creamos una componente que esté en un paquete fuera de esta jerarquía, no será detectado por el escaneo automático. ¡CUIDADO! Es un error muy frecuente. 

## AUTOCONFIGURACIÓN Y USO DE @SPRINGBOOTAPPLICATION
* Múltiples elementos de configuración.
* Clases anotadas con @Configuration.
* Uso de properties. 

### AUTOCONFIGURACIÓN CON SPRING BOOT
* Se obtiene gracias a @SpringBootApplication (o @EnableAutoconfiguration).
* Configura nuestra aplicación en función de las dependencias jar que encuentre en el classpath. (Si añadimos la dependencia de H2 sin configuración, autoconfigura una base de datos en memoria.)

### CÓMO VER LA CONFIGURACIÓN POR DEFECTO DE UN PROYECTO
```
$ mvnw --debug spring-boot:run
```
### CÓMO DESHABILITAR UN ELEMENTO ESPECÍFICO DE LA AUTOCONFIGURACIÓN
* Si nos interesa que no se aplique un elemento específico de autoconfiguración, lo podemos deshabilitar con:
```java
@EnableAutoConfiguration(exclude=...) 
```
* También lo podemos hacer mediante la propiedad spring.autoconfigure.exclude, que acepta una lista de clases (preferiblemente, nombres cualificados: paquete.nombre).