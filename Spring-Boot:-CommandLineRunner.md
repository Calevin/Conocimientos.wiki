Se trata de una interfaz muy útil, ya que nos permite definir fragmentos de código que se lanzarán justo al iniciar la aplicación.

 Ejemplo usando una expresión lambda para devolver el objeto:
```java
@Bean
CommandLineRunner initData(EmpleadoRepository repositorio) {
    return (args) -> {
        //código a ejecutar
    };
}
```

  Como los demás métodos anotados con @Bean, lo podemos definir en una clase anotada con @Configuration o en la clase @SpringBootApplication.

### Links
https://dzone.com/articles/spring-boot-applicationrunner-and-commandlinerunne

https://zetcode.com/springboot/commandlinerunner/
