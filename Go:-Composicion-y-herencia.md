### ¿Que es composicion?

```
 Composición es una técnica para construir estructuras complejas combinando otras más simples.
 En lugar de decir “A hereda de B”, decís “A tiene un B” o “A usa B”.
```

En Go, NO existe herencia clásica como en Java, C++, PHP, etc.

### ¿Cómo se hace Composición en Go?
En cambio, Go favorece la composición como mecanismo para reutilizar y extender comportamiento

Mediante incrustación de structs (struct embedding). Es decir: un struct incluye otro struct como campo, sin nombre de campo (campo anónimo).

```go
type Direccion struct {
    Ciudad string
    Pais   string
}

type Persona struct {
    Nombre string
    Direccion // << Composición embebida
}

```

Uso:

```go
p := Persona{
    Nombre: "Laura",
    Direccion: Direccion{
        Ciudad: "Buenos Aires",
        Pais:   "Argentina",
    },
}

fmt.Println(p.Ciudad) // ¡Acceso directo!

```

### También se puede componer métodos

```go
type Logger struct{}

func (l Logger) Log(msg string) {
    fmt.Println("LOG:", msg)
}

type Servicio struct {
    Logger
}

func main() {
    s := Servicio{}
    s.Log("Hola desde el servicio") // Llama al método de Logger
}

```

### Bonus: Interfaces + Composición
Go combina muy bien interfaces con composición:
```go
type Lector interface {
    Leer() string
}

type Libro struct{}

func (l Libro) Leer() string {
    return "Leyendo libro"
}

type Kindle struct {
    Libro // Composición
}

```

```
Kindle hereda el método Leer() de Libro, y como coincide con la interfaz Lector, Kindle también es un Lector. Todo sin declarar nada explícito.
```