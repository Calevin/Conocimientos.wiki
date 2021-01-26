# JWT (JSON Web Token)
## Qué es un JWT?
* Estándar de código abierto basado en JSON para crear tokens de seguridad
* La autenticación viaja en el header de la petición:
```
Authorization: Bearer <token>
```

## Partes que lo conforman:

* [Header] JOSE (JavaScript Object Signing and Encryption): Define el Algoritmo y el tipo de token
* [Payload] Claims (solicitud): Almacena información, por ejemplo: Usuario, Fecha de caducidad
* [Signature] Hash: Validador del resto de la información, agarra las 2 partes previa y las encripta segun el algoritmo seleccionado

## HMAC
 JWT usa Hashed Message Authentication Code, requiere una clave para obtener el mismo hash

## Creación y uso
1) Petición: -> /login (con user/pass) 
2) Respuesta: <- (Token Autenticación)

**Siguientes peticiones usan el (Token Autenticación) para autenticarse**

3) Petición: -> /productos (con Token Autenticación adjunto)
4) Token se valida contra el **Filtro jwt** para ver si es valido o no, si es valido da acceso

## Node y JWT
1)  Instalar dependencias
 ```
npm install --save jsonwebtoken express-jwt
 ```
2) Crear request para login
```javascript
const jwt =  require("jsonwebtoken")
//...
app.post('/login',(req, res) => {
  const usuario=req.body;
  if(usuario.nombre=='admin' && usuario.clave=='pass'){
    var token = jwt.sign({id:usuario.nombre},'superclave',{expiresIn:'2h'});
    res.send(token);
  } else {
    res.sendStatus(401);
  }
})
 ```
3) agregar uso de jwt en express
```javascript
const expressJwt = require("express-jwt")

//algorithms: ['HS256'] evita error "algorithms should be set"
//Proteger todas las url con 'superclave' excepto el login
app.use(expressJwt({ secret: 'superclave', algorithms: ['HS256'] }).unless({path:['/login']}));
```
## Typescript
```
npm install @auth0/angular-jwt --save
```

## Java
```Java
package com.calevin.unmarket.domain.service;
//...
@Service
public class MarketUserDetailsService implements UserDetailsService {
    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        return new User("calevin", "{noop}unapass", new ArrayList<>());
    }
}
```

```Java
package com.calevin.unmarket.web.security;
//...
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {

    @Autowired
    private MarketUserDetailsService marketUserDetailsService ;

    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.userDetailsService(marketUserDetailsService );
    }

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.csrf().disable().authorizeRequests().antMatchers("/**/authenticate").permitAll()
                .anyRequest().authenticated();
    }

    @Override
    @Bean
    public AuthenticationManager authenticationManagerBean() throws Exception {
        return super.authenticationManagerBean();
    }
}
```

```Java
package com.calevin.unmarket.web.security;
//...
@Component
public class JWTUtil {
    private static final String KEY = "pl4tz1";

    public String generateToken(UserDetails userDetails) {
        return Jwts.builder().setSubject(userDetails.getUsername()).setIssuedAt(new Date())
                .setExpiration(new Date(System.currentTimeMillis() + 1000 * 60 * 60 * 10))
                .signWith(SignatureAlgorithm.HS256, KEY).compact();
    }

    public boolean validateToken(String token, UserDetails userDetails) {
        return userDetails.getUsername().equals(extractUsername(token)) && !isTokenExpired(token);
    }

    public String extractUsername(String token) {
        return getClaims(token).getSubject();
    }

    public boolean isTokenExpired(String token) {
        return getClaims(token).getExpiration().before(new Date());
    }

    private Claims getClaims(String token) {
        return Jwts.parser().setSigningKey(KEY).parseClaimsJws(token).getBody();
    }
}
```

```Java
package com.calevin.unmarket.web.security;
//...
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {

    @Autowired
    private MarketUserDetailsService marketUserDetailsService;

    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.userDetailsService(marketUserDetailsService);
    }
}
```
```Java
package com.calevin.unmarket.web.controller;
//...
@RestController
@RequestMapping("/auth")
public class AuthController {

    @Autowired
    private AuthenticationManager authenticationManager;

    @Autowired
    private MarketUserDetailsService marketUserDetailsService;

    @Autowired
    private JWTUtil jwtUtil;

    @PostMapping("/authenticate")
    public ResponseEntity<AuthenticationResponse> createToken(@RequestBody AuthenticationRequest request) {
        try {
            authenticationManager.authenticate(new UsernamePasswordAuthenticationToken(request.getUsername(), request.getPassword()));
            UserDetails userDetails = marketUserDetailsService.loadUserByUsername(request.getUsername());
            String jwt = jwtUtil.generateToken(userDetails);

            return new ResponseEntity<>(new AuthenticationResponse(jwt), HttpStatus.OK);
        } catch (BadCredentialsException e) {
            return new ResponseEntity<>(HttpStatus.FORBIDDEN);
        }
    }
}
```

### Links
[Securizando un API Rest con JWT y roles](https://www.adictosaltrabajo.com/2019/03/07/securizando-un-api-rest-con-jwt-y-roles/)

[Securizar un API REST utilizando JSON Web Tokens](https://www.adictosaltrabajo.com/2017/09/25/securizar-un-api-rest-utilizando-json-web-tokens/)