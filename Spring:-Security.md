# Spring: Security
### @EnableWebSecurity
 Habilita seguridad web
```Java
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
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