En Go, los errores se manejan como valores, no como excepciones (try/catch), lo cual lo hace explícito y predecible.

**Toda función que puede fallar, retorna un segundo valor del tipo error.**

```go
package main

import (
    "errors"
    "fmt"
)

func dividir(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("no se puede dividir por cero")
    }
    return a / b, nil
}

func main() {
    resultado, err := dividir(10, 0)
    if err != nil {
        fmt.Println("Error:", err)
        return
    }
    fmt.Println("Resultado:", resultado)
}

```

### El tipo "error"
Es una interfaz integrada:

```go
type error interface {
    Error() string
}
```

Cualquier tipo que implemente ese método, es un error válido.

### Ejemplo con un error personalizado

```go
type ErrorDivZero struct{}

func (e ErrorDivZero) Error() string {
    return "División por cero personalizada"
}

func dividir(a, b float64) (float64, error) {
    if b == 0 {
        return 0, ErrorDivZero{}
    }
    return a / b, nil
}
````

