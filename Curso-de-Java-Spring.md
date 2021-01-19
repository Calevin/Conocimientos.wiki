## Conocer qué es una aplicación autocontenida
 Las arquitecturas modernas nos sugieren tener pequeñas aplicaciones o pequeños servicios que interactúen entre si, en vez de una gran aplicación. 

 Cada aplicación internamente contiene su propio servidor de aplicaciones, con una configuración totalmente independiente una de la otra.

 Spring Boot es el proyecto de Spring para crear aplicaciones autocontenidas, nos permite olvídanos completamente de la arquitectura y enfocarnos únicamente en desarrollo, delegando a Spring Boot labores como configuración de dependencias, desplegar nuestros servicios o aplicación a un servidores de aplicaciones para enfocarnos únicamente en crear el mejor código posible.

 Para eso Spring Boot utiliza internamente un servidor de aplicaciones embebido o un contenedor de aplicaciones embebido, por defecto Spring Boot utiliza TOMCAT pero podemos hacerlo también con JETTY o con UNDERTOW.

## Crear nuestra aplicación con Spring Initializr
[Spring Initializr](https://start.spring.io/)

[Ejemplo usado](https://start.spring.io/#!type=maven-project&language=java&platformVersion=2.4.2.RELEASE&packaging=jar&jvmVersion=11&groupId=com.calevin&artifactId=un-market&name=un-market&description=Proyecto%20para%20crear%20una%20API%20con%20Spring&packageName=com.calevin.un-market&dependencies=web)

* Project: Maven Project
* Language: Java
* Spring Boot: 2.4.2
* Packaging: jar
* Java: 11 

## Iniciando
```
git init

git remote add origin https://github.com/Calevin/UnMarketSpringBoot.git
```

## Hola Mundo
 Java
```Java
@RestController
@RequestMapping("/saludar")
public class HolaMundoController {
	
	@GetMapping("/holamundo")
	public String saludar() {
		return "HOLA MUNDO SPRING BOOT";
	}
}
```
 Ruta local de la app: **http://localhost:8080/saludar/holamundo**

## Configurar Spring Boot
 La configuración se hace mediante el archivo application.properties

 Ejemplo modificando el conext path de la app en el archivo: application.properties
```
server.servlet.context-path=/un-market/api
```
 Ahora el path pasa a ser: **http://localhost:8080/un-market/api/saludar/holamundo**

[Lista de propiedades que podemos personalizar.](https://docs.spring.io/spring-boot/docs/current/reference/html/appendix-application-properties.html)

### Profiles
 Activar un profile, en este caso usaría el archivo application-dev.properties

 application.properties
```
spring.profiles.active=dev
```
application-dev.properties
```
server.servlet.context-path=/dev/un-market/api
```
 En la consola se ve
```
c.calevin.unmarket.UnMarketApplication   : The following profiles are active: dev
```
 Ahora el path pasa a ser: **http://localhost:8080/dev/un-market/api/saludar/holamundo**

[Profiles](https://docs.spring.io/spring-boot/docs/current/reference/html/spring-boot-features.html#boot-features-profiles)

## Crear la estructura del proyecto

```
mkdir -p domain/{dto,repository,service} persistance/{entity,crud} web/controller
```
```
.
├── pom.xml
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com
│   │   │       └── calevin
│   │   │           └── unmarket
│   │   │               ├── domain
│   │   │               │   ├── dto
│   │   │               │   ├── repository
│   │   │               │   └── service
│   │   │               ├── UnMarketApplication.java
│   │   │               ├── persistance
│   │   │               │   ├── crud
│   │   │               │   └── entity
│   │   │               └── web
│   │   │                   └── controller
│   │   └── resources
│   │       ├── application.properties
│   │       ├── application.yaml
│   │       ├── keystore
│   │       │   └── rtc4j.p12
│   │       ├── static
│   │       └── templates
│   └── test
│       └── java
│           └── com
│               └── calevin
│                   └── unmarket
│                       └── UnMarketApplicationTests.java
```

La estructura del proyecto será de la siguiente manera:

1. DOMINIO:
* DTO y objetos del dominio (Contexto de la aplicación)
* Servicios: Puente entre los controladores y la capa de persistencia.
* Especificación de repositorios: Interfaces que determinan las reglas que debe cumplir la persistencia para actuar entre los objetos de dominio y la DB.

2. WEB: 
* Controladores de API Rest.

3. PERSISTENCIA:
* Repositorios: Implementan las especificaciones que tiene la capa de DOMINIO.
* Entities: Mapean y actúan como tablas de la DB.

## ¿Qué es JPA?
Jpa es una especificación de Java, estándar, para un framework ORM. Quiere decir que son una serie de reglas que Java define para que cualquier framework que quiera interactuar con la BD de Java, tenga que seguir.

Los frameworks mas populares de Java para este fin son:

* Hibernate
* TopLink
* EclipseLink
* ObjectDB

### Anotaciones JPA
JPA utiliza anotaciones para conectar clases a tablas de la BD y así evitar hacerlo de manera nativa con SQL.

* @Entity: Indica a una clase de java que esta representando una tabla de nuestra BD.
* @Table: Recibe el nombre de la tabla a la cual esta mapeando la clase.
* @Column: Se le pone a los atributos de la clase, no es obligatoria, se indica sólo cuando el nombre de la columna es diferente al nombre del atributo de la tabla.
* @Id y @EmbededID: Es el atributo como clave primaria de la tabla dentro de la clase. @id se utiliza cuando es clave primaria sencilla y * @EmbededID cuando es una clave primaria compuesta.
* @GeneratedValue: Permite generar automáticamente generar valores para las clases primarias en nuestras clases
* @OneToMany and @MatyToOne: Para Representar relaciones

## qué es Spring Data
 Spring Data NO es una implementación de JPA, sino mas bien es un proyecto que usa JPA para ofrecer funcionalidades extra en la gestión de tareas desde Java a las base de datos.

Spring Data internamente tiene varios subproyectos, entre ellos: **Spring Data JPA** y **Spring Data JDBC**, para conectarnos a BD relacionales (SQL). **Spring Data MongoDB** y **Spring Data Cassandra**, son proyectos para conectarnos a BD no relacionales.

La tarea principal de Spring Data es optimizar tareas repitivas.

Spring data nos provee de repositorios sin código, nos permiten hacer todo tipo de operaciones en BD (CRUD) sin utilizar una linea de código.

También nos provee de auditorías transparentes, por ello, posee un motor de auditorias que nos permite saber cuando se insertó un registro, cuando se borró, cuando se actualizo en la BD, etc.

### Implementación en el proyecto Market
Se agrega mediante maven el repositorio Spring Boot Starter Data JPA, se copia el group y el name en las dependencias del archivo build.gradle de nuestro proyecto quedando de la siguiente manera.
```xml
<!-- https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-data-jpa -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```
 Conector para mysql
```
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
</dependency>
```