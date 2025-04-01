Una Receiver Function es una función que se asocia a un tipo (estructuras normalmente) y se comporta como un método. Sirve para darle "comportamiento" a una estructura de datos.

```go
package main

import "fmt"

// Definimos una estructura
type Persona struct {
    Nombre string
    Edad   int
}

// Método con receiver: Persona
func (p Persona) Saludar() {
    fmt.Printf("Hola, soy %s y tengo %d años\n", p.Nombre, p.Edad)
}

// Otro método, pero con receiver tipo puntero
func (p *Persona) CumplirAnios() {
    p.Edad++
}
  
func main() {
    p := Persona{Nombre: "Laura", Edad: 30}
    
    p.Saludar()       // Hola, soy Laura y tengo 30 años
    p.CumplirAnios()  // Aumenta la edad en 1
    p.Saludar()       // Hola, soy Laura y tengo 31 años
}

```