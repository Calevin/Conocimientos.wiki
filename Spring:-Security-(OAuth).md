## Autenticación OAuth 2.0
* Estándar abierto para la autorización de APIs.
* Permite compartir información entre sitios sin compartir de la identidad.
* Mecanismo utilizado por grandes compañías, como Google, Facebook, Microsoft, Twitter y Github.
* Implementa diferentes flujos de autenticación: _authorization code flow, resource owner password credential flow, implicit flow, ..._  

###  Se definen varios roles
* Dueño del recurso
* Cliente
* Servidor de recursos protegidos
* Servidor de autorización. 

## Flujo
| Paso | Direccion de la comunicacion           | Evento                                                                      |
|:----:|:--------------------------------------:|:----------------------------------------------------------------------------|
| 1    | cliente -> servidor dueño del recurso  | Petición de autenticación (redirige al servidor de autorización)            |
| 2    | servidor dueño del recurso <-> servidor de autorización | Identificación y consentimiento                            |
| 3    | cliente <- servidor dueño del recurso  | Código de autorización concedida (url de callback)                          |
| 4    | cliente -> servidor de autorización    | Solicitud de un token al servidor de autorización usando el codigo recibido |
| 5    | cliente <- servidor de autorización    | Devolucion de un token de acceso por el servidor de autorización            |
| 6    | cliente -> servidor de recursos        | Solicitud del recurso protegido usando el token de acceso                   |
| 7    | cliente <- servidor de recursos        | Respuesta del servidor con los recursos solicitados                         |