
https://dev.to/tienbku/spring-boot-login-example-eid

## Autenticación utilizando JWT
* Json Web Token.
* Realmente no es un estándar de autenticación.
* Se trata de un estándar para la creación de tokens de acceso que permiten propagar la identidad y privilegios.
* La información puede ser verificada y confiable, porque está firmada digitalmente.
* No obliga a que el servidor maneje la sesión. 

## Flujo

| Paso | Direccion de la comunicacion | Evento                                                         | 
|:----:|:----------------------------:|:---------------------------------------------------------------|
| 1    | cliente -> servidor          | POST /login con usuario y contraseña (request al login)        |
| 2    | servidor...                  | Se crea el token JWT con el secreto                            |
| 3    | cliente <- servidor          | Se devuelve el JWT                                             |
| 4    | cliente -> servidor          | Se envía el JWT en el encabezado Authorization (otros requests)|
| 5    | servidor...                  | Se comprueba la firma del token. Se obtiene el recurso         |
| 6    | cliente <- servidor          | Se responde con el recurso protegido                           |

## JJWT: Java JWT
 Spring Security, de forma nativa, nos permite utilizar JWT en el contexto del uso del framework OAuth2.0

 Si queremos implementar la autenticación basada en JWT nosotros, necesitamos alguna librería externa. 

* Java / Android
* Integrable vía Maven/Gradle
* Uso ampliamente extendido
* Actualizada recientemente y con frecuencia

### JJWT: funcionalidades
*  Construir un token con sus diferentes partes:
```java
String jws = Jwts.builder().setSubject("Joe").signWith(key).compact();
```
* Construimos un JWT con un claim sub con el valor Joe
* Firmamos el JWT con un algoritmo adecuado (HMAC-SHA256)
* Lo compactamos en un String:```eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJKb2UifQ.1KP0SsvENi7Uz1oQc07aXTL7kpQG5jBNIybqr60AlD4 ```
* Parsear un token, verificando así si está correctamente firmado
* Comprobar si ha expirado (ExpiredJwtException)
* Comprobar si no está bien formado (MalformedJwtException)
* Comprobar si la firma no es válida (SignatureException) 

### Maven
```xml
<!-- https://mvnrepository.com/artifact/io.jsonwebtoken/jjwt-impl -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.10.7</version>
    <scope>runtime</scope>
</dependency>
<!-- https://mvnrepository.com/artifact/io.jsonwebtoken/jjwt-api -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.10.7</version>
</dependency>
<!-- https://mvnrepository.com/artifact/io.jsonwebtoken/jjwt-jackson -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.10.7</version>
    <scope>runtime</scope>
</dependency>
```
### Ejemplo
```java
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.SignatureAlgorithm;
import io.jsonwebtoken.security.Keys;
import java.security.Key;

// We need a signing key, so we'll create one just for this example. Usually
// the key would be read from your application configuration instead.
Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256);

String jws = Jwts.builder().setSubject("Joe").signWith(key).compact();
```
 Resultado:
```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJKb2UifQ.1KP0SsvENi7Uz1oQc07aXTL7kpQG5jBNIybqr60AlD4

```

## Spring Security y JWT 

 Se implementa la seguridad a través de controladores y filtros:
* Controlador de autenticación: Tomará el usuario y contraseña y, si es válido, construirá el token.
* Filtro de autorización: Tomará un token y, si es válido, permitirá realizar la petición. 

[VER EJEMPLO](https://github.com/Calevin/RestCrudSpringBoot/commit/78706651741cb65fdbe07fb93817c6e5b2ac7031)