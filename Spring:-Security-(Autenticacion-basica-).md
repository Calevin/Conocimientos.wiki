## Autenticación básica 
 Método para que un cliente (o navegador web) pueda enviar las credenciales de un usuario (usuario y contraseña) al servidor. 

* Mecanismo más elemental de autenticación a través de HTTP.
* Definido en el RFC 1945 y RFC 2617
* No es elegante, pero cumple su función.
* Es simple, pero poco fiable.
* No obliga al uso de cookies ni de formularios de acceso.
* Simple de implementar, pero puede ser no adecuada en muchas situaciones.
* No está pensado para canales públicos. Las credenciales se envían en Base64 (no es un cifrado, solo una

codificación).
## Flujo

| Paso | Direccion de la comunicacion | Evento                             | 
|:----:|:----------------------------:|:-----------------------------------|
| 1    | cliente -> servidor          | Solicitud de un recurso protegido  |
| 2    | cliente <- servidor          | Solicitud de usuario y contraseña  |
| 3    | cliente -> servidor          | Envío de usuario:contraseña        |
| 4    | cliente <- servidor          | Respuesta con el recurso protegido |

**NOTA: ESTO PASA EN CADA REQUEST**

## Autenticación: lado cliente
 Se utiliza el encabezado Authorization

 La cabecera se construye siguiendo estos pasos
* Se concatenan nombredeusuario, :, y constraseña
* La cadena se codifica en Base64
* el método de autorización es Basic, seguido de un espacio.

 Un ejemplo sería Authorization: ```Basic dXNlcjoxMjM0``` siendo las credenciales user y 1234. 

## Autenticación: respuesta del servidor
* Si la autenticación tiene éxito, se devuelve el recurso solicitado
* Si no, se debe devolver un código 401 No autorizado
* La respuesta incluirá además: Una cabecera WWW-Authenticate
```
WWW-Authenticate: Basic realm="TheRealm"
```

## AuthenticationEntryPoint
* Se invoca cuando la autenticación falla
* Implementación por defecto: BasicAuthenticationEntryPoint
* Podemos (y es lo mejor) proporcionar nuestra propia implementación.
* Además del código de respuesta (401) y la cabecera indicada por el RFC correspondiente, se enviaría un mensaje de error JSON. 
### Ejemplo
 Clase custom
```java
@Component
public class CustomBasicAuthenticationEntryPoint extends BasicAuthenticationEntryPoint {
```
 Configuracion de uso
```java
@Configuration
@EnableWebSecurity
public class ConfiguracionSeguridad extends WebSecurityConfigurerAdapter {
private final CustomBasicAuthenticationEntryPoint customBasicAuthenticationEntryPoint;
//...
    @Override
    protected void configure(HttpSecurity http) throws Exception {
    	http
    		.httpBasic()
    		.authenticationEntryPoint(customBasicAuthenticationEntryPoint)
//...
    }
}
```

## Ejemplo Spring Boot
 ver commit: https://github.com/Calevin/RestCrudSpringBoot/commit/a9ef3f371cc62588cad1208273c21b966fe728a1