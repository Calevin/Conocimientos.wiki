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