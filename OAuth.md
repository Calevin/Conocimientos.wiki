##Autenticación OAuth 2.0
* Estándar abierto para la autorización de APIs.
* Permite compartir información entre sitios sin compartir de la identidad.
* Mecanismo utilizado por grandes compañías, como Google, Facebook, Microsoft, Twitter y Github.
* Implementa diferentes flujos de autenticación: authorization code flow, resource owner password credential flow, implicit flow, ... 

## ¿Por qué surge OAuth?
* Paliar la necesidad del envío continuo de credenciales entre cliente y servidor.
* Integración con aplicaciones de terceros.
* El usuario delega la capacidad de realizar ciertas acciones en su nombre.
* Al desarrollar una aplicación, no tenemos necesidad de almacenar username/password del usuario. 

## Algunos conceptos
* OAuth 2.0 es un framework para la autorización (control de acceso) no para la autenticación.
* Roles: intervienen varios actores, que desgranaremos en las próximas lecciones.
* Flujos: en función de alguno de los tipos de actores, el flujo entre los diferentes actores podrá variar (i.e.: aplicaciones nativas vs. aplicaciones web). 

## Roles
 En OAuth2 Se definen varios roles
* Dueño del recurso (Owner)
* Cliente (Client)
* Servidor de recursos protegidos (Resource Server)
* Servidor de autorización (Authorization Server) 

### Dueño del recurso
* El propietario del recurso es el "usuario" que da la autorización a una aplicación, para acceder a su cuenta.
* El acceso de la aplicación a la cuenta del usuario se limita al "alcance" de la autorización otorgada (ejemplo: acceso de lectura o escritura).
* Se le llama el dueño de los recursos porque, si bien la API no es tuya los datos que maneja si lo son. 

### Cliente
* El cliente es la aplicación que desea acceder a la cuenta del usuario.
* Antes de que pueda hacerlo, debe ser autorizado por el usuario, y dicha autorización debe ser validada por la API.
* Este cliente puede ser una aplicación web, móvil, de escritorio, para Smart TV, un dispositivo IoT, otra API, etcétera. 

### Servidor de autorización
* Es el responsable de gestionar las peticiones de autorización.
* Verifica la identidad de los usuarios y emite tokens de acceso a la aplicación cliente.
* En muchas ocasiones, estará implementado por un tercero conocido (Facebook, Twitter, Github, Google, Okta, ….)
* Puede formar parte de la misma aplicación que el servidor de recursos. 

### Servidor de recursos 
* Será nuestra API, el servidor que aloja el recurso protegido al que queremos acceder.
* Puede formar parte de la misma aplicación que el servidor de autenticación.

## OAuth2: Flujo

| Paso | Direccion de la comunicacion           | Evento                                                                      |
|:----:|:--------------------------------------:|:----------------------------------------------------------------------------|
| 1    | cliente -> servidor dueño del recurso  | Petición de autenticación (redirige al servidor de autorización)            |
| 2    | servidor dueño del recurso <-> servidor de autorización | Identificación y consentimiento                            |
| 3    | cliente <- servidor dueño del recurso  | Código de autorización concedida (url de callback)                          |
| 4    | cliente -> servidor de autorización    | Solicitud de un token al servidor de autorización usando el codigo recibido |
| 5    | cliente <- servidor de autorización    | Devolucion de un token de acceso por el servidor de autorización            |
| 6    | cliente -> servidor de recursos        | Solicitud del recurso protegido usando el token de acceso                   |
| 7    | cliente <- servidor de recursos        | Respuesta del servidor con los recursos solicitados                         |

## Consentimient0
 Procedimiento que nos permite verificar qué pide la aplicación de nosotros (usuarios dueños de los recursos).

 OAuth 2.0 permite asegurarnos de que los usuarios sean conscientes, y de que el permiso se tenga que dar explícitamente.

## Scopes o ámbitos 
* Relacionado con el consentimiento
* Son los permisos que concedemos al cliente para realizar determinadas operaciones con un recurso protegido en nombre de un usuario.
* Deben ser lo más concretos posibles (para que no haya equívocos). 

## Endpoints 
Para autorizar la aplicación y obtener el token, necesitamos algunos
servicios (endpoints) con los que interactuar.
* Authorization (/oauth/authorize): para la autorización de la aplicación.
* Token (/oauth/token): para la obtención del token. 