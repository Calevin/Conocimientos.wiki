## Spring Data
 Opciones:
* Se puede usar directamente JDBC
* Se puede utilizar directamente Hibernate
* Podemos usar JPA sobre Hibernate
* También tenemos disponible Spring Data.

 Características Spring Data:
* Ofrece un modelo consistente de programación para acceder a datos.
* Facilita el uso de bases de datos relacionales y NoSQL
* Proyecto paraguas para muchos subproyectos. 

## Spring Data JPA
* Integra todas las funcionalidades de JPA con Spring Data

## Ejemplo:
* StacK: H2(SGBD) -> JDBC -> Hibernate -> JPA -> Spring Data JPA
* Embebible (Maven)
* ACID
* Ligero 

### Dependencias Maven
Para usar Spring Data JPA
```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```
Para poder utilizar H2
```
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

### Links
https://spring.io/projects/spring-data

