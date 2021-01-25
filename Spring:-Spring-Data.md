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

### Spring Data JPA ofrece varios mecanismos
* Derivadas del nombre del método
* @Query: Consultas JPQL/Consultas nativas SQL
* Consultas con QueryDSL
* Consultas con Query By Example
* Consultas con Criteria API 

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

### Propiedades en application.properties para Spring Data JPA
```yml
# URL jdbc de conexión a la base de datos
# spring.datasource.url=jdbc:h2:mem:db
spring.datasource.url=jdbc:h2:./openwebinars

# Usuario y contraseña de la base de datos
spring.datasource.username=sa
spring.datasource.password=

# Habilitamos la consola de H2
# http://localhost:{server.port}/h2-console
# En nuestro caso http://localhost:9000/h2-console
spring.h2.console.enabled=true

# Habilitamos los mensajes sql en el log
spring.jpa.show-sql=true
```

### Links
https://spring.io/projects/spring-data

