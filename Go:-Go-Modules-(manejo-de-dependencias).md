Desde Go 1.11 (y oficialmente desde 1.13), Go Modules es el sistema por defecto para gestionar dependencias. Es la manera moderna y recomendada de trabajar en cualquier proyecto Go serio.

### ¿Qué es un módulo en Go?

Un módulo es una unidad de código Go versionado.

Está definido por un archivo go.mod en la raíz del proyecto.

Este archivo:

* Declara el nombre del módulo
* Declara la versión de Go
* Registra las dependencias del proyecto y sus versiones

### Ejemplo
```go
module github.com/sebadev/mi-proyecto

go 1.24

require (
    github.com/gin-gonic/gin v1.9.1
    github.com/google/uuid v1.3.0
)

```

### Comandos clave para manejar dependencias
1. ```go get```: Agrega dependencias
```go get github.com/gin-gonic/gin```
* Descarga la librería
* La registra en go.mod
* Crea o actualiza go.sum (verificación de versiones y hash)

2. ```go mod tidy```: Limpia y sincroniza
```go mod tidy```
* Elimina dependencias no usadas
* Agrega las faltantes que el código está usando
* Ordena go.mod y go.sum

```Recomendado ejecutarlo después de cambios en imports o al limpiar el proyecto.```

3. ```go mod download```: Descarga explícitamente las dependencias (útil para CI/CD)

4. ```go list -m all```: Lista todas las dependencias actuales (incluyendo transitivas)

### ¿Qué es go.sum?

Un archivo que registra hashes verificados de todas las dependencias directas e indirectas.

Es una medida de seguridad: asegura que las dependencias no cambien silenciosamente.

### ¿Dónde se guardan las dependencias?
En el cache global de Go:
```~/go/pkg/mod```

No se descargan dentro del proyecto como en node_modules de Node.js.
