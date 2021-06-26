https://developers.google.com/learn/pathways/java-cloud-fundamentals
https://docs.spring.io/spring-boot/docs/current/reference/html/application-properties.html

# [Spring](https://spring.io/)
 Spring es un framework de código abierto para la creación de aplicaciones empresariales Java; tiene estructura modular y una gran flexibilidad para implementar diferentes tipos de arquitecturas según las necesidades de la aplicación. 

 Fronted esta derivando a framework JS mientras que que se usan tecnologías como Spring para montar el backend en un API Rest.

**Spring se despliega autocontenido**:
* Desarrollo: con servidor web embebido (Tomcat/Jetty) y con base de datos embebida (H2/Mongodb)
* Producción: con servidor web embebido (Tomcat/Jetty) y base de datos externa (Oracle/MySQl/etc)
 
 Los servidores de aplicaciones (GlassFish/TemEE/JBoss/WebSphere/WebLogic) se volvieron pesados, costosos, lentos para evolucionar, en cambio Spring es un framework ligero y de código abierto.
 Esta organizado por módulos independientes, y pueden integrarse con otros frameworks, adopta rápido nuevas tendencias.

* Spring Framework: El Spring basico
* Spring Boot: Resuelve dependencias, hace enbebido el servidor web, la DB, etc
* Spring Data: Resuelve la capa DAO
* Spring Security: Seguridad
* Spring Batch: Procesos en lotes
* Spring Rest Docs
* Spring Cloud:
* Spring Social: Conectarse con redes sociales
* Spring LDAP:
* Spring HATEOAS:
* Spring ...

## [Spring Framework](https://spring.io/projects/spring-framework)
 El nucleo de todo

## [Spring Boot](https://spring.io/projects/spring-boot)
* Facilita la creación de aplicaciones, gestionando las dependencias y embebiendo en el JAR final las aplicaciones complementarias necesarias (motor BD, ORM, servidor web, etc...)
* La mayoría de las aplicaciones Spring Boot necesitan muy poca configuración de Spring

## Inyección de dependencias
* Spring framework implementa la DI (Dependency Injection), se hace responsable de crear objetos, configurarlos y ensamblarlos. _Es una gran Factoria._
* A los objetos manejados por la Factoria se los denomina **beans**
* El interface ApplicationContext es el responsable de construir la Factoria a partir de metadatos, mediante Anotaciones/XML/Codigo Java
* Spring no puede inyectar a una clase que no sea un bean (toda clase que tenga un @Autowired va a tener el @Component o similar)

## Bean
### Definición: 
```@Component```: Anotación genérica. Estereotipos posibles:
* ```@Controller``` Uso: Capa presentación 
* ```@Repository``` Uso: Capa de datos
* ```@Service``` Uso: Capa de lógica de negocio

### Alcance:
* ```@Scope("singleton")```
* ```@Scope("prototype")```

### Inyección: 
* ```@Autowired```: en constructores/atributos/metodo set
* ```@Qualifier("type-bean")``` Califica el bean **de un** tipo
### Ciclo de vida: 
* EN EL CONSTRUCTOR NO SE HAN RESUELTO LAS DEPENDENCIAS!!
* ```@PostConstruct```
* ```@PreDestroy``` **EN EL CONSTRUCTOR NO SE HAN RESUELTO LAS DEPENDENCIAS** 

## Recursos
 Acceso a ficheros de recursos para configuración de la aplicación
### Tipos: 
* properties
* yaml
* json...
### Localización: 
* ```@PropertySource("classpath:application.properties")``` Valor por defecto: src/main/resources
* ```@PropertySource("file:///C:/Temp/application.properties")``` En la ruta indicada
* ```@PropertySource("http://server/application.properties")``` En la URL indicada
### Acceso: 2 Opciones
* Opcion 1: ```@Value("${prop.name}") private String name;``` 
* Opcion 2: Se debe pedir la inyección del bean enviroment y consultar la propiedad

## Test
 4 "niveles":

### Test Unitarios
* Se pueden realizar mediante JUnit, sin inyección de Spring
### Test Unitarios con inyección de Spring
* Se deben incluir las siguientes anotaciones en la clase de Test
```Java
@ExtendWith(SpringExtension.class)
@SpringBootTest
@TestPropertySource(locations = "classpath:test.properties")
```
### Test Unitarios, inyección de mocks 
* Mock: Es un objeto que imita el comportamiento de otro objeto de una forma controlada y simplificada
* Se utiliza la inyección de Spring para instanciar la clase de prueba e inyectarle el mock

### Test de Integracion
* Se utiliza la inyección de Spring para instanciar la clase de prueba y todos sus beans dependientes 

# LINKS:
[Repo](https://github.com/miw-upm/betca-spring)

http://www.jtech.ua.es/j2ee/publico/spring-2012-13/sesion01-apuntes.html
