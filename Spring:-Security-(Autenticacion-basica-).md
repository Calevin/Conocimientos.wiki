## Autenticación básica 

* Mecanismo más elemental de autenticación a través de HTTP.
* Definido en el RFC 1945 y RFC 2617
* No es elegante, pero cumple su función.
* Es simple, pero poco fiable.
* No obliga al uso de cookies ni de formularios de acceso.

## Flujo

| Paso | Direccion de la comunicacion | Evento                             | 
|:----:|:----------------------------:|:-----------------------------------|
| 1    | cliente -> servidor          | Solicitud de un recurso protegido  |
| 2    | cliente <- servidor          | Solicitud de usuario y contraseña  |
| 3    | cliente -> servidor          | Envío de usuario:contraseña        |
| 4    | cliente <- servidor          | Respuesta con el recurso protegido |

**NOTA: ESTO PASA EN CADA REQUEST**