```
Access to XMLHttpRequest at 'http://localhost:8080/producto/' from origin 'null' has been blocked by CORS policy: 
No 'Access-Control-Allow-Origin' header is present on the requested resource. 
```
# Cross-Origin Resource Sharing (CORS)
## Que es
 CORS es una especificación del W3C implementada por casi todos los navegadores que permite especificar qué dominios estarán autorizados para qué. 

 Es Mecanismo que utiliza cabeceras HTTP adicionales para permitir a un cliente (User-Agent) acceder a recursos desde un (servidor) origen diferente al sitio (servidor) actual.

 Mecanismo por el cual se puede limitar/retringir el uso de recursos de dominios fuera de del dominio propio de la web vía cabeceras HTTP.

## Por que?

 Por razones de seguridad, los navegadores prohíben las llamadas AJAX a recursos que residen fuera del origen actual.

 Por ejemplo, mientras revisas tu cuenta bancaria en una pestaña, podrías tener el sitio web evil.com en otra pestaña. Los scripts de evil.com no deberían poder realizar solicitudes AJAX a la API de tu banco (¡retirar dinero de tu cuenta!) utilizando sus credenciales.

## Ventajas del uso de CORS
* Permite indicar quién puede acceder a nuestros recursos
* También permite indicar cómo se puede acceder (métodos HTTP) (Puedes habilitar GET… Y deshabilitar PUT, DELETE, ...)

## SpringBoot 
### @CrossOrigin
 Disponible desde Spring 4.2. Se puede usar  nivel de método o de clase (controlador).

 Atributos:
* origins: lista de orígenes permitidos (también *)
* methods: lista de métodos HTTP soportados (también *)
* maxAge: duración máxima en segundos de la duración de la caché 
* allowCredentials: (true) permite que se incluyan cookies (u otras credenciales de usuario).
* allowedHeaders: indica que encabezados se pueden utilizar (además de los básicos).
* exposedHeaders: indica que encabezados se pueden exponer como parte de la respuesta (por defecto, solo unos pocos).
### Ejemplos

```java
@CrossOrigin(origins = "http://localhost:9001")
@GetMapping("/producto")
public ResponseEntity<?> obtenerTodos() {
//…
} 
```

@CrossOrigin a nivel de clase
```java
@CrossOrigin(origins = "http://localhost:9001",
methods={RequestMethod.GET, RequestMethod.POST})
@RestController
@RequiredArgsConstructor
public class ProductoController {
 // ...
} 
```
### Spring permite realizar una configuración global.
 Similar al uso de filtros. Se puede combinar con @CrossOrigin

* Definir algunos elementos a nivel global.
* Matizar otros a nivel de método/clase

### Global generica
```java
@Bean
public WebMvcConfigurer corsConfigurer() {
	return new WebMvcConfigurer() {
		@Override
		public void addCorsMappings(CorsRegistry registry) {
			registry.addMapping("/**");
		}
		
	};
}
```

### Global mas especifica
```java
@Bean
public WebMvcConfigurer corsConfigurer() {
	return new WebMvcConfigurer() {
		@Override
		public void addCorsMappings(CorsRegistry registry) {
			registry.addMapping("/producto/**")
				.allowedOrigins("http://localhost:9001")
				.allowedMethods("GET", "POST", "PUT", "DELETE")
				.maxAge(3600);
		}
		
	};
}
```