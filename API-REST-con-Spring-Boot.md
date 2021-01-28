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
public List<Producto> obtenerTodos() {
	return productoRepositorio.findAll();
}
```
* Uno en particular -> @GetMapping(“/producto/{id}”)
```java
@GetMapping("/producto/{id}")
public Producto obtenerUno(@PathVariable Long id) {
	return productoRepositorio.findById(id).orElse(null);
}
```
### Create
* @PostMapping(“/producto”)
```java
@PostMapping("/producto")
public Producto nuevoProducto(@RequestBody Producto nuevo) {
	return productoRepositorio.save(nuevo);
}
```
### Update
* @PutMapping(“/producto/{id}”)
```java
@PutMapping("/producto/{id}")
public Producto editarProducto(@RequestBody Producto editar, @PathVariable Long id) {
	return productoRepositorio
			.findById(id)
			.map( p -> productoRepositorio.save(editar) )
			.orElse(null);
}
```

### Delete
* @DeleteMapping(“/producto/{id}”)
```java
@DeleteMapping("/producto/{id}")
public Producto borrarProducto(@PathVariable Long id) {
	return productoRepositorio
			.findById(id)
			.map( p -> {
				productoRepositorio.deleteById(id);
				return p;
			})
			.orElse(null);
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
