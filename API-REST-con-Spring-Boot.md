# API REST con Spring Boot
## @RestController
 Combina @Controller y @ResponseBody
```Java
@RestController
public class PersonaController {
  @GetMapping("/persona")
  public Persona getPersona(@RequestParam Optional<String> nombre) {
    return new Persona (nombre);
  }
}
```
## Mapeo de rutas a operaciones CRUD
### Read
* Todos -> @GetMapping(“/producto”)

```Java
@GetMapping("/producto")
public ResponseEntity<List<Producto>> obtenerTodos() {
	List<Producto> productos = productoRepositorio.findAll();
	if (productos.isEmpty()) {
		return ResponseEntity.notFound().build();
	} else {
		return ResponseEntity.ok(productos);
	}
}
```
* Uno en particular -> @GetMapping(“/producto/{id}”)
```java
@GetMapping("/producto/{id}")
public Producto obtenerUno(@PathVariable Long id) {
	return productoRepositorio.findById(id)
			.orElseThrow(() -> new NotFoundException(id));
}
```
### Create
* @PostMapping(“/producto”)
```java
@PostMapping("/producto")
public ResponseEntity<Producto> nuevoProducto(@RequestBody Producto nuevo) {
	return ResponseEntity.status(HttpStatus.CREATED).body(productoRepositorio.save(nuevo));
}
```
### Update
* @PutMapping(“/producto/{id}”)
```java
@PutMapping("/producto/{id}")
public ResponseEntity<Producto> editarProducto(@RequestBody Producto editar, @PathVariable Long id) {
	return productoRepositorio
			.findById(id)
			.map( p -> ResponseEntity.ok(productoRepositorio.save(editar)))
			.orElse(ResponseEntity.notFound().build());
}
```

### Delete
* @DeleteMapping(“/producto/{id}”)
```java
@DeleteMapping("/producto/{id}")
public ResponseEntity<?> borrarProducto(@PathVariable Long id) {
	return productoRepositorio
			.findById(id)
			.map( p -> {
				productoRepositorio.deleteById(id);
				return ResponseEntity.status(HttpStatus.NO_CONTENT).build();
			})
			.orElse(ResponseEntity.notFound().build());
}
```
## Clases HttpEntity, RequestEntity y ResponseEntity
* HttpEntity: representa una petición o respuesta HTTP, consistente en una serie de encabezados y un cuerpo.
* RequestEntity: extensión de HttpEntity que añade un método (verbo HTTP) y una URI
* ResponseEntity: extensión de HttpEntity que añade un código de respuesta (HttpStatus).

## RequestEntity 
ResponseEntity: extensión de HttpEntity que añade un código de respuesta (HttpStatus).

### Códigos de respuesta según petición

| Verbo HTTP | Código operación correcta | Código operación incorrecta |
|------------|---------------------------|-----------------------------|
| GET        | 200 OK                    | 404 Not Found               |
| POST       | 201 Create                |                             |
| PUT        | 200 OK                    | 404 Not Found               |
| DELETE     | 204 No Content            |                             |

## @ControllerAdvice
* Especialización de @Component para clases que declaran los métodos @ExceptionHandler, @InitBinder o @ModelAttribute para ser compartidos entre múltiples clases de @Controller.
* @RestControllerAdvice es una especialización que unifica @ControllerAdvice y @ResponseBody.
* Para manejar una excepción, se escogerá el primer método dentro de la clase @ControllerAdvice que esté anotado para trata la excepción (con ExceptionHandler).
* Puede existir más de una clase anotada con @ControllerAdvice.
* En tal caso, puede ser recomendable el uso de @Order o @Priority para establecer una predecencia en el tratamiento de errores.
* En caso de varias opciones para una excepción dentro de una clase, escogerá la más cercana a la raíz (FileNotFoundException vs IOException).
* Si no indicamos nada, la anotación hace que la clase trate posibles excepciones producidas en cualquier controlador.

### Parametrización
* @ControllerAdvice("my.chosen.package")
* @ControllerAdvice(value = "my.chosen.package")
* @ControllerAdvice(basePackages = "my.chosen.package")
* @ControllerAdvice(basePackageClasses = MyClass.class)
* @ControllerAdvice(assignableTypes = MyController.class)
* @ControllerAdvice(annotations = RestController.class) 

### ResponseEntityExceptionHandler
 Según la propia documentación de Spring, se trata de una clase base conveniente para las clases @ControllerAdvice que desean proporcionar un manejo centralizado de excepciones en todos los métodos @RequestMapping a través de los métodos @ExceptionHandler.

 Proporciona una larga lista de métodos que podemos sobrescribir
* handleExceptionInternal
* handleMissingPathVariable
* handleTypeMismatch 

### handleExceptionInternal
 Según la documentación, es un único lugar para personalizar el cuerpo de respuesta de todos los tipos de excepción.
 
 Si lo sobrescribimos, y lo personalizamos con nuestra clase ApiError, el resto de errores manejados por la clase base ResponseEntityExceptionHandler utilizarán nuestra clase de error.

## ResponseStatusException
ver: https://openwebinars.net/academia/aprende/api-rest-spring-boot/7246/