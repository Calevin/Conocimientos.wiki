# Spring: Security
* Ofrece servicios de seguridad a aplicaciones Java EE.
* Integración muy sencilla con proyectos Spring/Spring MVC a través de Spring Boot.
## Dos procesos:
* Autenticación: ¿quién eres?
* Autorización: ¿para qué tienes permiso?

## Módulos
 Desde Spring Security 3, el código se encuentra dividido en diferentes .jars, para separar claramente funcionalidades y dependencias de terceros.

 Algunos de ellos son:
* Core: contiene los elementos centrales de autenticación y control de acceso.
* Web: contiene los filtros y el código que articula la infraestructura de seguridad de una aplicación web
* LDAP: provee los mecanismos necesarios para la autenticación vía LDAP.
* OAuth 2.0 Core: provee las clases e interfaces para dar soporte al framework OAuth 2.0 y OpenID Connect Core 1.0
* OAuth 2.0 Client: proporciona el soporte cliente para OAuth 2.0 y OpenID Connect Core 1.0. 

### Java Filter (WEB/REST)
* Funcionalidad que se coloca entre el cliente y un servlet.
* Permite dejar pasar una petición, rechazarla o añadir una determinada funcionalidad.
* Uno de sus usos clásicos es la seguridad.

## Maven
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

### Spring Boot y Spring Security
 Al ejecutar un proyecto Spring Boot con la dependencia de Spring Security, suceden varias cosas automáticamente:
 
* Se habilita la configuración por defecto, a través de un filtro, llamado springSecurityFilterChain.
* Se crea un bean de tipo UserDetailsService con un usuario llamado user y una contraseña aleatoria que se imprime por consola.
* Se registra el filtro en el contenedor de servlets para todas las peticiones.

 Aunque no ha configurado mucho, tiene muchas consecuencias:
* Requiere autenticación para interactuar con nuestra aplicacińo
* Genera un formulario de login por defecto.
* Genera un mecanismo de logout
* Protege el almacenamiento de la constraseña con BCrypt.
* Prevé contra ataques CSRF, Session Fixation, Clickjacking…

## Autenticación
 Spring Security proporciona un interfaz, AuthenticationManager, que implementa el patrón estrategia:
```java
public interface AuthenticationManager {
  Authentication authenticate(Authentication authentication) {
      throws AuthenticationException;   
  }  
}
```
  Un AuthenticationManager puede hacer tres cosas con su único método:
* Devolver un Authentication (normalmente con authenticated=true)
* Lanzar una excepción de tipo AuthenticationException
* Devolver null 

### ProviderManager
 La implementación más usada de AuthenticationManager es ProviderManager, el cual delega en una cadena de instancias de tipo AuthenticationProvider.

 Un AuthenticationProvider se parece a un AuthenticationManager, ya que solo añade un nuevo método que permite verificar si la instancia soporta un determinado tipo de Authentication.

* Un ProviderManager puede soportar diferentes mecanismos de autenticación en una sola aplicación.
* Un ProviderManager puede tener un padre, que puede consultar si todos sus provider han devuelto null.
* Si no hay un padre disponible, una respuesta null se transforma en una excepción (AuthenticationException).
* En ocasiones, se puede tener grupos de recursos (por ejemplo, recursos web en un determinado path), y cada grupo tener su propio AuthenticationManager. * Si establecemos una jerarquía, algunos grupos podrían compartir un padre como mecanismo global de autenticación.
* También es común usar ConfigAttributes basados en expresiones SpEL, como isAuthenticated() o hasRole(‘THEROLE’). 

### AuthenticationManagerBuilder
 Spring Security ofrece algunos mecanismos rápidos de configuración de un AuthenticationManager.

 El más común es el uso de un AuthenticationManagerBuilder. Este permite configurar rápidamente:
* Autenticación en memoria
* JDBC
* LDAP
* Un servicio de UserDetailsServices personalizado

## Autorización
 Una vez que la autenticación ha sido exitosa, pasamos al control de acceso, a través de la interfaz AccessDecisionManager.

* Hay 3 implementaciones de esta interfaz, y todas delegan en una cadena de AccessDecisionVoter (algo así como el ProviderManager).
* Un AccessDecisionVoter considera un Authentication y un objeto seguro (este objeto es genérico y puede representar cualquier cosa, como un recurso web). 
* El objeto seguro es decorado a través de una colección de ConfigAttributes.
* Los ConfigAttributes decoran un objeto con metadatos para  determinar el nivel de permisos requeridos para acceder a él.
* La interfaz ConfigAttribute es muy sencilla, y tiene solo un método que devuelve un String.
* Esta cadena codifica, de alguna forma, la intención del propietario del recurso. Por ejemplo, es típico el nombre de un rol, como ROLE_ADMIN o ROLE_AUDIT.
* También es común usar ConfigAttributes basados en expresiones SpEL, como isAuthenticated() o hasRole(‘THE_ROLE’).

### Configuración de la autorización
 Se pueden configurar estos AccessDecisionVoter a través de diferentes mecanismos:
* Extendiendo la clase WebSecurityConfigurerAdapter (ver mas abajo) y el uso de AntMatchers (patrones de rutas)
* A través de anotaciones (@PreAuthorize y @PostAuthorize) 

## Algunas clases e interfaces de Spring Security
### WebSecurityConfigurerAdapter (Clase)
* Clase base para nuestra clase de configuración de seguridad web.
* Suele venir acompañada de @Configuration + @EnableWebSecurity.
* Métodos convenientes para configurar la autenticación y la autorización. 
* [ConfiguracionSeguridad (EJEMPLO)](https://github.com/Calevin/RestCrudSpringBoot/commit/a9ef3f371cc62588cad1208273c21b966fe728a1#diff-29d28ff74765c80e42f7ab34241c4823c73b6809c7a9ae93a9412a260716242d)

### @EnableWebSecurity
* Sirve para conmutar (apagar) la configuración por defecto aplicada por Spring Boot, y añadir la nuestra.
* Se utiliza anotando una clase que extienda a WebSecurityConfigurerAdapter. 

### Authentication (Interface)
* Interfaz que extiende a Principal
* Representa un token para realizar la autenticación, o para un principal una vez autenticado.
* Normalmente se almacena en el contexto de seguridad (SecurityContext) manejadop por el (SecurityContextHolder)
* Spring Security tiene decenas de clases que lo implementan
* Interfaz nuclear en la autenticación. 

### AuthenticationManagerBuilder
* Builder utilizado para construir un AuthenticationManager.
* Permite construir, fácilmente, un AuthenticationManager en memoria, LDAP, JDBC o con UserDetailsService.
* Se suele configurar sobrescribiendo el método configure(AuthenticationManagerBuilder) de la clase WebSecurityConfigurerAdapter. 

Ejemplo uso en un ConfiguracionSeguridad extends WebSecurityConfigurerAdapter:
```Java
@Override
protected void configure(AuthenticationManagerBuilder auth) throws Exception {
	auth.userDetailsService(userDetailsService).passwordEncoder(passwordEncoder);
}
```

### UserDetails
* Interfaz que representa la información nuclear de un usuario.
* Almacena la información que posteriormente será encapsulada en un objeto de tipo Authentication.
* Las implementaciones de esta interfaz deben verificar bien cada método, para saber qué atributos no deben ser nulos.
* Es implementado por la clase org.springframework.security.core.userdetails.User

### User
* Objeto modelo que incluye la información de un usuario obtenido por un UserDetailsService.
* Se puede usar directamente, extenderla o implementar la interfaz UserDetails.
* La implementación de equals y hashCode se basa en el atributo username.
* Incluye las Authorities del usuario. 
* [Usuario implements UserDetails (EJEMPLO)](https://github.com/Calevin/RestCrudSpringBoot/commit/834f813f89e97da5b179a68f8af85158958eeecf#diff-8b157ea4a0972d8ffabd2d1e1649e774b0379910e41ae3be5880d94f6fc7766d)

### GrantedAuthority
* Representa un privilegio individual.
* Se pueden usar con perspectiva de grano fino ```CAN_READ_SOME_ENTITY_PROPERTY```
* El nombre es arbitrario.
* Solo un método, que devuelve la representación como String.
* En ocasiones, pueden representar a un rol con el prefijo ROLE_ 

```Java
public class Usuario implements UserDetails {

	private Set<RolUsuario> roles;
//...
	@Override
	public Collection<? extends GrantedAuthority> getAuthorities() {
		return this.roles.stream()
				.map(ur -> new SimpleGrantedAuthority("ROLE_" + ur.name()))
				.collect(Collectors.toList());
	}
```

### SimpleGrantedAuthority
* Implementación concreta y muy básica de GrantedAuthority.
* Almacena una representación en un String de una authority concedida a un objeto de tipo Authentication. 

### UserDetailsService
* Interfaz que es capaz de cargar la información de un usuario.
* Se puede utilizar como DAO (Data Access Object).
* Es utilizado por DaoAuthenticationProvider (un AuthenticationProvider que obtiene la información de los usuarios a través de un UserDetailsService).
* Un solo método, UserDetails loadUserByUsername(String).
* Se suele utilizar cuando almacenamos la información de los usuarios a través de Spring Data y el uso de entidades.
* [CustomUserDetailsService (EJEMPLO)](https://github.com/Calevin/RestCrudSpringBoot/commit/834f813f89e97da5b179a68f8af85158958eeecf#diff-67ad1c55ff162b346ee4c4f3ae1a2cb241168d36920c9a6c6f11d470d5c0e70d)

## Diferentes mecanismos de autenticación en un API REST
* Básica (basic)
* JWT (Json Web Tokens)
* OAuth 2.0 

---

## Paso 1: Configuración de la seguridad
* Crear paquete seguridad
* La clase extiende de WebSecurityConfigurerAdapter (caso web, tipo Spring MVC)
* La clase anotada con @EnableWebSecurity

 Habilita seguridad web
```Java
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
```

## Paso 2: Configurar el método de autenticación (WEB)
* Autenticación: ¿Quién soy?

```Java
// Ejemplo en memoria. Contraseñas harcodeada (usuario admin/admin)
@Override
protected void configure(AuthenticationManagerBuilder auth) throws Exception {
	auth
		.inMemoryAuthentication()
		.passwordEncoder(NoOpPasswordEncoder.getInstance())
		.withUser("admin")
		.password("admin")
		.roles("ADMIN");	
}
```
Solo con este código ya tenemos:
* Requisito de autenticación en todas las URLs
* Generación de un formulario de login
* Permitir el acceso a un usuario con Username "admin" y Password "admin"
* Permitir hacer logout
* Prevención de ataques CSRF, entre otras (Session Fixation, X-XSS-Protection, Clickjacking, …)
* Integración con métodos del api Servlet (HttpServletRequest): getRemoteUser(), getUserPrincipal(), isUserInRole(...), login(...),  logout() 
* La clase de configuración ha registrado un filtro de Servlet especial, llamado springSecurityFilterChain. Es una cadena de filtros responsable de toda la seguridad (proteger las URLs, validar usuario y contraseña, redirigir al formulario de login, …)

## Paso 3: Autorización
* Autorización: ¿para qué tengo permiso?
* Se configura mediante un objeto de tipo HttpSecurity.
* Uso de method chain. 

```Java
@Override
protected void configure(HttpSecurity http) throws Exception {
	http
		.authorizeRequests()
			// Recursos necesarios para el login (evita que la seguridad lo bloquee)
			.antMatchers("/webjars/**", "/css/**").permitAll()
			// Cualquier otro request debe ser autenticado
			.anyRequest().authenticated()
			// Definir formulario login
			.and().formLogin()
			.loginPage("/login")
			// Formulario permitidos a todos
			.permitAll()
			// Permitir logout
			.and().logout();
			
}
```

### UserDetailsServices 
 Clase para proveer los usuarios del sistema, se debe implementar el metodo:
```Java
@Override
public UserDetails loadUserByUsername(String username) throws UserNameNotFoundException {
    Usuario user = repo.findByNombre(username);

    List<GrantedAuthority> roles = new ArrayList<>();
    roles.add(new SimpleGrantedAuthority("ADMIN));

    UserDetails userDet = new User(us.getNombre(), us.getClave(), roles);
}
```

### Links
[Integrar el login de Google en tu App con OAuth2 y Spring Security](https://www.adictosaltrabajo.com/2013/07/08/spring-security-o-auth-google/)