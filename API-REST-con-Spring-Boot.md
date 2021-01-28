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
* Uno en particular -> @GetMapping(“/producto/{id}”)
### Create
* @PostMapping(“/producto”)
### Update
* @PutMapping(“/producto/{id}”)
### Delete
* @DeleteMapping(“/producto/{id}”)

## RequestEntity 
ResponseEntity: extensión de HttpEntity que añade un código de respuesta (HttpStatus).

### Códigos de respuesta según petición

| Verbo HTTP | Código operación correcta | Código operación incorrecta |
|------------|---------------------------|-----------------------------|
| GET        | 200 OK                    | 404 Not Found               |
| POST       | 201 Create                |                             |
| PUT        | 200 OK                    | 404 Not Found               |
| DELETE     | 204 No Content            |                             |
