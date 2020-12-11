# JWT (JSON Web Token)
 Partes que lo conforman:

* JOSE (JavaScript Object Signing and Encryption): Define el Algoritmo y el tipo de token
* Claims (solicitud): Almacena información, por ejemplo: Usuario, Fecha de caducidad
* Hash: Validador del resto de la información

## HMAC
 JWT usa Hashed Message Authentication Code, requiere una clave para obtener el mismo hash

## Creación
1) Petición: -> /login (con user/pass) 
2) Respuesta: <- (Token Autenticación)

**Siguientes peticiones usan el (Token Autenticación) para autenticarse**

3) Petición: -> /productos (con Token Autenticación)