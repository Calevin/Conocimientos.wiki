## ¿QUÉ PATRONES DE DISEÑO USAREMOS CON SPRING?
* Inyección de dependencias
* Singleton (Ámbitos de bean): restringe la creación de objetos de un tipo a uno solo
* Prototype Ámbitos de bean: permite la creación de nuevos objetos duplicándolos.
*  Proxy (AOP): proporciona un sustituto o representante de un objeto, para controlar el acceso a este
* Modelo-Vista-Controlador (Spring MVC): separa la lógica y los datos de la interfaz y el control de peticiones.
* Front Controller (Spring MVC): un solo controlador maneja todas las peticiones.
* Factory (Spring IoC): centralización de la construcción de objetos.

## INVERSIÓN DE CONTROL E INYECCIÓN DE DEPENDENCIAS
* Principio de diseño (o patrón)
* El objetivo es conseguir desacoplar objetos.
* Propuesto por Martin Fowler
* Idea principal : Dejar que sea otro el que controle el flujo del programa (por ejemplo, un framework)

### Principio de Hollywood
```No nos llames. Nosotros te llamaremos a ti.```

## INYECCIÓN DE DEPENDENCIAS
* Es una forma de inversión de control.

## LA BASE DEL IoC CONTAINER
 Paquetes:
* org.springframework.beans
* org.springframework.context

 Los elementos más básicos:
* BeanFactory: lo elemental para poder manejar cualquier bean objeto.
* ApplicationContext: superset del anterior. Añade AOP, manejo de recursos, internacionalización, contextos específicos, etc...

### BEANS
* Un objeto (cualquiera) gestionado por nuestro contenedor de inversión de control.
* Se crean con los metadatos que nosotros proporcionamos (por ejemplo, xml).
* Debemos darle un id único dentro del contenedor.
* También debemos indicar la clase sobre la que definimos el bean.

### ¿CÓMO PUEDO USAR EL CONTENEDOR DE IoC?
* org.springframework.context.ApplicationContext: Responsable de crear instancias, configurar y ensamblar los beans.
* Se consigue a través de los metadatos: XML/Anotaciones/Java

```java
// 1. getBean con ID y casting
saludador1 = (Saludator) appContext.getBean("saludator");

// 2. getBean con ID y tipo
saludador2 = appContext.getBean("saludator", Saludator.class);

// 3. getBean con tipo
saludador3 = appContext.getBean(Saludator.class);
```

### TIPOS DE INYECCIÓN DE DEPENDENCIAS
* Vía setter (o property)
* Vía constructor
* Referencias entre beans

### INYECCIÓN AUTOMÁTICA
* Spring permite la inyección automática entre beans que se necesitan.
* Busca candidatos dentro del contexto.

 Ventajas:
* Reduce la configuración necesaria
* Útil durante el desarrollo. Permite requerir objetos sin configurarlo explícitamente.

## ÁMBITO DE UN BEAN
* Cuando definimos un bean (por ejemplo, en XML) creamos una receta.
* Esta nos permite crear instancias reales de la clase sobre la que definimos el bean.
* A partir de esa receta, es posible crear muchas instancias.
* Podemos configurar el ámbito de un bean a nivel de configuración (sin tener que hacerlo al viejo estilo).

### ÁMBITO SINGLETON
* Solamente se crea una instancia compartida de esa clase.
* Toda las referencias que obtengamos a ese bean serán el mismo objeto en memoria.
* Es el ámbito por defecto.

### ÁMBITO PROTOTYPE
* Se crea una instancia cada vez que se le requiere.
* Estas instancias se crean en tiempo de ejecución.

## ÁMBITOS WEB
* Solo disponibles con un contexto web (por ejemplo, XmlWebApplicationContext).
* En caso de usar otros no web (por ejemplo ClassPathXmlApplicationContext) producirá excepción.
* Ámbitos: Request, Session, Application, WebSocket.

### ÁMBITO REQUEST
* Se creará un objeto por cada petición HTTP.
* Cuando la petición termina de procesarse, se descarta el objeto.

### ÁMBITO SESSION
* Se creará un objeto por cada sesión HTTP que se cree.
* Cuando la sesión se destruye, se descarta el objeto.

### ÁMBITO APPLICATION
* Se creará un objeto por cada ServletContext.
* En la práctica, se trata de un objeto por cada instancia de la aplicación.

## CICLO DE VIDA DE UN BEAN
* Podemos interactuar mediante callbacks
* Después de que se instancie/Antes de que se destruya.
* Interfaces InitializingBean y DisposableBean.
* También a través de XML.

## BEANPOSTPROCESSOR
 Spring permite extender el contenedor de IoC.

 BeanPostProcessor es un interfaz que nos permite gestionar:
* Instanciación
* Configuración
* Inyección de dependencias
* Podemos definir cuantos procesadores necesitemos.

Spring define algunos BeanPostProcessor útiles:
* AutowiredAnnotationBeanPostProcessor
* RequiredAnnotationBeanPostProcessor
* CommonAnnotationBeanPostProcessor
* PersistenceAnnotationBeanPostProcessor

## @REQUIRED
* Nos permite indicar que una propiedad debe ser necesariamente inyectada.
* No indica cómo cómo debe realizarse la inyección: Explícita, Autowired, etc..
* Si no se satisface, produce una excepción.
* Permite evitar NPE

## @AUTOWIRED
**@Inject: sería la equivalente al uso de la anotación de Spring @Autowired**
* Tiene el mismo efecto que la configuración vía XML.
* Busca un bean adecuado y lo inyecta en la dependencia.
* Se realiza un autocableado byType

### ¿DÓNDE PUEDO USAR @AUTOWIRED?
* Método setter
```java
@Autowired
public void setPeliculaDao(PeliculaDao peliculaDao) {...}
```
* Definición de la propiedad
```java
@Autowired
private PeliculaDao peliculaDao;
```
* Constructor
```java
@Autowired
public PeliculaService(PeliculaDao peliculaDao) {...}
```
### USO DE @AUTOWIRED
* Se pueden mezclar los 3 tipos de uso de autowired.
* En la propiedad es muy cómodo.
* Si el método setter tiene alguna “lógica especial”, sería adecuado.
* Para atributos final, usamos el constructor

### @AUTOWIRED NO SATISFECHO
**Si @Autowired no encuentra ningún bean candidato produce excepción.**

 Podemos modificar este comportamiento para que deje la dependencia sin satisfacer, pero sin excepción:
* @Autowired(required=false)
* @Nullable (Spring 5)
* Optional<?> (Java 8)

## USO DE PRIMARY Y @QUALIFIER
**@Named: sería la equivalente al uso de la anotación de Spring @Qualifier**
### PROBLEMAS CUANDO HAY MÁS DE UN BEAN DE UN TIPO
* @Autowired no funciona correctamente cuando hay más de un candidato de un mismo tipo.
* Necesitamos un mecanismo que nos permita indicar qué bean es el más adecuado o el seleccionado.

### PROPIEDAD PRIMARY
* A nivel XML
* Permite indicar un bean primus inter pares
* Si hay más de un bean de un tipo, y uno de ellos marcado como primary, @Autowired inyectará dicho bean.
* Si hay más de un bean primary, se lanza excepción.
* Valor por defecto primary=false

### USO DE @QUALIFIER
* Nos permite afinar mucho más el autocableado.
* Podemos seleccionar que bean específico (de entre varios de un tipo) queremos inyectar.
* Mecanismo extensible.

 El mecanismo más sencillo es usar el nombre del bean.
```java
@Autowired
@Qualifier("catalogoClasicas")
private CatalogoPeliculas catalogoPeliculas;
```
 También podemos usar @Qualifier a nivel de argumento de un método.
```java
@Autowired
public void prepare(@Qualifier("main") MovieCatalog movieCatalog) {
```
### EXTENDIENDO @QUALIFIER
 Podemos crear nuestras propias anotaciones para extender @Qualifier
```java
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Qualifier
public @interface Epoca {
    String value();
}
```
 Uso
```java
@Autowired
@Epoca("clasicas")
private CatalogoPeliculas catalogoPeliculas;
```
## USO DE @POSTCONSTRUCT Y @PREDESTROY
```java
@PostConstruct
public void init() { … }
@PreDestroy
public void destroy() { … }
```
## ESCANEO DE COMPONENTES
* Hasta ahora hemos tenido que declarar en XML todos nuestros beans.
* Las anotaciones permiten ahorrarnos mucho xml verboso.
* Aun así, es necesaria la declaración xml.
* Spring proporciona la posibilidad de detectar candidatos a ser beans gestionados por el contenedor.

## ESCANEO DE COMPONENTES
* Los candidatos serán clases específicas (incluso según un criterio de búsqueda) y que tengan la metainformación necesaria.
* Declaramos un paquete base sobre el que hacer el escaneo:
```xml
<beans ...>
  <context:component-scan
     base-package="com.openwebinars.stereotypes" />
</beans>
```

## ESCANEO DE COMPONENTES
* Los candidatos estarán anotados con algún estereotipo. El más básico es @Component.
```java
@Component
public class PeliculaService {
  @Autowired
  private PeliculaDao peliculaDao;
  //..
}
```
## ESTEREOTIPOS
* @Component: Estereotipo básico. Los demás son derivados de él.
* @Service: orientado a las clases servicio, lógica de negocio, ...
* @Repository: clases de acceso a datos (DAO)
* @Controller: clases que sirven para gestionar las peticiones recibidas.

## JAVACONFIG
* Spring soporta la configuración vía código Java.
* Nos permite prescindir por completo de XML.
* Podemos combinar el uso de JavaConfig con las anotaciones trabajadas en el bloque anterior.

### ANOTACIONES CLAVE
* @Configuration: A nivel de clase indica que una clase va a definir uno o más @Bean
* @Bean: A nivel de método. Equivalente a <bean … />
```java
@Configuration
public class AppConfig {
  @Bean
  public Saludator saludator() {
    return new Saludator();
  }
}
```
### INSTANCIACIÓN DEL CONTENEDOR
 Ahora usamos: AnnotationConfigApplicationContext. Recibe como argumento la/s clase/s que tienen alguna configuración.
```java
public static void main(String[] args) {
 ApplicationContext appContext = new
 AnnotationConfigApplicationContext(AppConfig.class);
 Saludator saludator = appContext.getBean(Saludator.class);
 //…
}
```
# INSTANCIACIÓN DEL CONTENEDOR
 Podemos usar el constructor vacío y registrar las clases.
```java
public static void main(String[] args) {
 AnnotationConfigApplicationContext ctx =
 new AnnotationConfigApplicationContext();
 ctx.register(AppConfig.class, OtherConfig.class);
 ctx.register(AdditionalConfig.class);
 ctx.refresh();
 MyService myService = ctx.getBean(MyService.class);
 myService.doStuff();
}
```
## USO DE @BEAN
@BEAN
* Anotación a nivel de método
* Define un bean <bean … />
* En clases: @Configuration: preferible. @Component (y derivados): lite mode
* Atributos: name, init-method, destroy-mehtod, autowiring (Con este enfoque, seguramente esto se configure vía anotaciones)

### DECLARACIÓN DE UN BEAN
* Un método anotado @Bean
* El tipo de retorno es el tipo del bean
* El nombre por defecto es el nombre del método.
```xml
<bean id="transferService"
 class="com.acme.TransferServiceImpl"/>
```
```java
@Bean
public TransferServiceImpl transferService() {
 return new TransferServiceImpl();
}
```

### DECLARACIÓN DE UN BEAN
 El tipo de retorno puede ser un interfaz o supertipo de la clase instanciada.
```java
@Bean
public TransferService transferService() {
 return new TransferServiceImpl();
}
```
### DEPENDENCIAS DE UN BEAN
* Un método @Bean puede recibir cero o más parámetros.
* Los objetos son dependencias del bean definido.
* El contenedor inyectará las mismas (al estilo de la inyección por constructor)

El contenedor se encargará de inyectar la dependencia de tipo AccountRepository.
```java
@Configuration
public class AppConfig {
 @Bean
 public TransferService transferService(AccountRepository accountRepository) {
   return new TransferServiceImpl(accountRepository);
 }
}
```

### ÁMBITO DE UN @BEAN
 Podemos definir su ámbito a través de anotaciones.
* Scope(“singleton”): por defecto
* Scope(“prototype”)
* @RequestScope: En un contexto web
* @SessionScope: En un contexto web
* @ApplicationScope: En un contexto web

### USO DE @PRIMARY
* Ante varios beans de un tipo, es el primer candidato (primus inter pares)
* A nivel de clase (@Component y derivados)
* A nivel de método (@Bean)
```java
@Primary
@Component
public class HibernateFooRepository extends FooRepository {
  public HibernateFooRepository(SessionFactory sessionFactory) {
  // ...
  }
}
```
```java
@Configuration
public class MovieConfiguration {
 @Bean
 @Primary
 public MovieCatalog firstMovieCatalog() { ... }
 @Bean
 public MovieCatalog secondMovieCatalog() { ... }
 // ...
}
```

## INYECCIÓN DE VALORES: @VALUE
 ¿Cómo podemos inyectar valores de tipo primitivo (por ejemplo, String)? con @Value
* Uso de ficheros de properties
* Variables de entorno
* Valores por defecto
* En realidad, podemos inyectar valores en otros tipos: wrapper, List, ...
```
mensaje=Hola a todos desde un fichero de propiedades!
```
```java
@Component
public class Saludator {
  @Value("${mensaje}")
  private String mensaje;
  public String saludo() {
    return mensaje;
  }
}
```