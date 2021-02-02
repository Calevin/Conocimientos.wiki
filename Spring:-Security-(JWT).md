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
