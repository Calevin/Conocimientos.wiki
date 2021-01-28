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