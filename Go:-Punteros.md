Un puntero es una variable que almacena la dirección de memoria de otra variable. Permite modificar valores originales sin copiar toda la estructura.

```go
package main

import "fmt"

func main() {
    x := 10
    p := &x          // p apunta a la dirección de x

    fmt.Println(x)   // 10
    fmt.Println(p)   // dirección en memoria (ej: 0xc0000120a0)
    fmt.Println(*p)  // 10 (valor al que apunta p)

    *p = 20          // modificamos el valor de x usando el puntero
    fmt.Println(x)   // 20
}

```

## Punteros en funciones
```go
package main

import "fmt"

func duplicar(n *int) {
    *n = *n * 2
}

func main() {
    x := 5
    duplicar(&x)     // Pasamos la dirección de x
    fmt.Println(x)   // 10
}

```

## Punteros y structs

```go
type Persona struct {
    Nombre string
    Edad   int
}

func cumplirAnios(p *Persona) {
    p.Edad++
}

func main() {
    p := Persona{Nombre: "Ana", Edad: 25}
    cumplirAnios(&p)
    fmt.Println(p.Edad)  // 26
}

```