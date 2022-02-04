# JWT (JSON Web Token)
## Qué es un JWT?
* Estándar de código abierto basado en JSON para crear tokens de seguridad (RFC 7519)
* La autenticación viaja en el header de la petición:
```
Authorization: Bearer <token>
```

* Es un mecanismo para propagar de forma segura la identidad (y claims o privilegios) entre dos partes.
* Los privilegios se codifican como objetos JSON.
* Estos objetos se usan en el cuerpo (payload) de un mensaje firmado digitalmente. 

## Partes que lo conforman:
Se trata de una cadena de texto con 3 partes codificadas en Base64. Las partes están separadas por un punto 

* [Header] JOSE (JavaScript Object Signing and Encryption): Define el Algoritmo y el tipo de token. Ejemplo: HS256 y JWT
* [Payload] Claims (solicitud): Almacena información, por ejemplo: Usuario, Fecha de caducidad. _Como nosotros generamos el token, podemos incluir todos
los datos que estimemos convenientes._
* [Signature] Hash: Validador del resto de la información, agarra las 2 partes previa y las encripta según el algoritmo seleccionado **ACA ESTA LA SEGURIDAD**

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ
.ikFGEvwDu0f30vBaA742D_wqPA5BBHXgUY6wwqab1w
```

## Firma de un token JWT
 La firma se construye de tal forma que podemos verificar que el remitente es quien dice ser, y que el mensaje no ha cambiado por el camino.
 
 Se construye como el HMACSHA256 de:

* Codificación en base64 de header
* Codificación en base 64 de payload
* Un secreto (establecido por la aplicación)

### Si alguien modifica el token por el camino:
```...iOiJKV1QiLCJhbGci…``` a ```...iOiRFH1QiLCJhbGci…```
* La comprobación de la firma no será correcta
* No podemos confiar en el token recibido, y deberíamos denegarlo.
* Siempre debemos verificar la firma de un token recibido. 

## HMAC
 JWT usa Hashed Message Authentication Code, requiere una clave para obtener el mismo hash

## Creación y uso
1) Petición: -> /login (con user/pass) 
2) Respuesta: <- (Token Autenticación)

**Siguientes peticiones usan el (Token Autenticación) para autenticarse**

3) Petición: -> /productos (con Token Autenticación adjunto)
4) Token se valida contra el **Filtro jwt** para ver si es valido o no, si es valido da acceso

---
# Ejemplos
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

[Para depurar tus tokens JWT](https://jwt.io/#debugger-io.)

https://hasura.io/blog/best-practices-of-using-jwt-with-graphql/

https://www.javainuse.com/spring/jwt

https://blog.softtek.com/es/autenticando-apis-con-spring-y-jwt

https://www.adictosaltrabajo.com/2017/09/25/securizar-un-api-rest-utilizando-json-web-tokens/