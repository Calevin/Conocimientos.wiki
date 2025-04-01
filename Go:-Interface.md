Una interface en Go es un conjunto de métodos que un tipo debe tener para ser considerado compatible.
```
Pero a diferencia de otros lenguajes como Java, no necesitás declarar explícitamente que un tipo implementa una interfaz.
Si un tipo tiene los métodos requeridos, automáticamente implementa la interfaz.
```
Esto se llama implementación implícita y es una de las joyas de Go

### ¿Para qué se usan las interfaces?
* Para definir contratos de comportamiento (sin acoplar tipos concretos)
* Para trabajar con polimorfismo sin herencia
* Para facilitar el testeo con mocks
* Para escribir código más flexible, desacoplado y reutilizable

### Ejemplo
```go
type Saludador interface {
    Saludar() string
}

type Persona struct {
    Nombre string
}

func (p Persona) Saludar() string {
    return "Hola, soy " + p.Nombre
}

func decirHola(s Saludador) {
    fmt.Println(s.Saludar())
}

func main() {
    p := Persona{Nombre: "Seba"}
    decirHola(p) // ✅ Persona implementa Saludador
}

```

## Ejemplo: fmt.Stringer

```go
type Stringer interface {
    String() string
}

type Producto struct {
    Nombre string
    Precio float64
}

func (p Producto) String() string {
    return fmt.Sprintf("%s: $%.2f", p.Nombre, p.Precio)
}

func main() {
    prod := Producto{"Café", 250.0}
    fmt.Println(prod) // Llama automáticamente a .String()
}

```

### ¿Que pasa si uso una instancia que no implemente la interface correcta?
**Go no compila**

En Go, la verificación de interfaces es estática (en tiempo de compilación, no en tiempo de ejecución).

Ejemplo de error
```
cannot use p (type Producto) as type Goleador in argument to definirJugada:
    Producto does not implement Goleador (missing patearAlArco method)

```