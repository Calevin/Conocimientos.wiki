# Spring: Annotations
## @Component
 Registra la clase como bean, permite que sea pedido al container (context)

## @Autowired
 Inyecta dependencias, se puede aplicar en constructores, setters o directamente atributos.

## @Qualifier
 En caso de tener varias clases que implementen una interface el @Autowired no va a saber cual usar, en ese caso se usa la annotations @Qualifier para especificar cual usar.

## @Scope
 Para definir el patrón de creación de bean, o el scope de vida del mismo
```Java
@Scope("prototype")
```

## @PostConstruct
 Método que se ejecuta después del constructor Bean (no funcionan con prototype, Spring no maneja el ciclo de vida de este tipo de objetos)

## @PreDestroy
 Método que se ejecuta después del apagado del contenedor Spring (no funcionan con prototype, Spring no maneja el ciclo de vida de este tipo de objetos)

## @Configuration
 Configuración sin usar archivo XML.
```Java
@Configuration
@ComponentScan("com.nombre.paquete")
public classs ClasePropioConfig{
    @Bean
    public creacionMiBean() {
        
    }
}

//Otra clase:
//ClasPathXmlApplicationContext contexto = ...
AnnotationConfigApplicationContext contexto = new AnnotationConfigApplicationContext(ClasePropioConfig.class)
```

## @Bean
 Pedir beans al contenedor sin usar un archivo xml
```Java
@Configuration
@ComponentScan("com.nombre.paquete")
public classs ClasePropioConfig{
    @Bean
    public MiBeanInterface miBeanImpl() { //Nombre del metodo se corresponde con el id del bean a inyectar
        return new MiBeanImpl();
    }
    @Bean
    public OtroBeanImpl beanNecesario(){  //Nombre del metodo se corresponde con el id del bean a inyectar
        return new OtroBeanImpl( miBeanImpl() );
    }
}

//Otra clase:
OtroBeanImpl otro = contexto.getBean("beanNecesario", OtroBeanImpl.class);
```

## @PropertySource y @Value
```Java
@Configuration
@ComponentScan("com.nombre.paquete")
@PropertySource("classpath:archivo.properties")
public classs ClasePropioConfig{
...
//Otra clase
@Value("${mailProperty})
private String mail;
```

## @Required
 Requerido. Va en el método set? y hay que definir un PostProcessor?

## @GetMapping
 Mapea el método una petición get

## @PostMapping
 Mapea el método una petición post

## @PutMapping
 Mapea el método una petición put

## @DeleteMapping
 Mapea el método una petición delete

## @RequestBody
 Mapea el json del request a una clase java, va en los parametros de un metodo con @PostMapping

## @PathVariable
 Mapea el valor por url de un parametro, va en los los parametros de un metodo que reciba datos por parametro como @DeleteMapping

## @PropertySource
 Para cargar properties, soporta rutas a archivo locales o via url de red

## @IdClass(ClaveCompuestaId.class)
