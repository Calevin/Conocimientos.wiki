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

| Paso | Direccion de la comunicacion           | Evento                    | 
|:----:|:--------------------------------------:|:--------------------------|
| 1    | cliente -> servidor dueño del recurso  | Petición de autorización  |
| 2    | cliente <- servidor dueño del recurso  | Concesión de autorización |
| 3    | cliente -> servidor de autorización    | Concesión de autorización |
| 4    | cliente <- servidor de autorización    | Token de acceso           |
| 5    | cliente -> servidor de recursos        | Token de acceso           |
| 6    | cliente <- servidor de recursos        | Recurso protegido         |