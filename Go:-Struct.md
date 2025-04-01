Un struct (estructura) es un tipo definido por el usuario que agrupa campos con distintos tipos. Es como un "molde" para crear objetos personalizados.

```go
package main

import "fmt"

type Persona struct {
    Nombre string    
    Edad   int

}

func (p *Persona) Saludar() {
    fmt.Printf("Hola, soy %s y tengo %d años\n", p.Nombre, p.Edad)
}

func main() {
    // Instanciamos una Persona
    p := Persona{Nombre: "Laura", Edad: 30}
    fmt.Println(p.Nombre) // Laura
    fmt.Println(p.Edad)   // 30

    p.Saludar()
}

```

### Contructor
```go
func NewPersona(nombre string, edad int) Persona {
    return Persona{Nombre: nombre, Edad: edad}
}

```

```go
p := NewPersona("Ana", 25)
```

### Structs anidados

```go
type Direccion struct {
    Ciudad  string
    Pais    string
}

type Persona struct {
    Nombre string
    Edad   int
    Dir    Direccion
}
```

``` Instanciación anidada
p := Persona{
    Nombre: "Eva",
    Edad:   28,
    Dir: Direccion{
        Ciudad: "Buenos Aires",
        Pais:   "Argentina",
    },
}
```