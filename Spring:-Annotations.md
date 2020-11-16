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