# Spring: Security
* Ofrece servicios de seguridad a aplicaciones Java EE.
* Integración muy sencilla con proyectos Spring/Spring MVC a través de Spring Boot.
## Dos procesos:
* Autenticación: ¿quién eres?
* Autorización: ¿para qué tienes permiso?
## Maven
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```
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
* Autenticación: ¿tú quién eres?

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

## paso 3: autorización
* Autorización: ¿para qué tienes permiso?
* Se configura mediante un objeto de tipo HttpSecurity.
* Uso de method chain. 

```Java
@Override
protected void configure(HttpSecurity http) throws Exception {
	http
		.authorizeRequests()
			.antMatchers("/webjars/**", "/css/**").permitAll()
			.anyRequest().authenticated()
			.and()
		.formLogin()
			.loginPage("/login")
			.permitAll()
			.and()
		.logout();
			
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