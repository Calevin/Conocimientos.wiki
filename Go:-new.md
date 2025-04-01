La función integrada new() en Go reserva memoria para un valor del tipo especificado y retorna un puntero a ese valor.

```go
e := new(Employee)
```

Crea un puntero a una nueva instancia de Employee, con todos los campos inicializados con valores cero.

Es equivalente a:
```go
var e *Employee = &Employee{}
```

### ¿Cuándo usar new()?
* Es útil si querés crear punteros a structs o tipos básicos sin inicialización.

    
Pero en Go moderno, es más común usar:
```go
e := &Employee{} // más idiomático
```
Ambos hacen lo mismo, pero &T{} te permite inicializar campos:
```go
e := &Employee{Nombre: "Ana", Edad: 30}
```

### Crear metodo "New"-Struct
```go

// *Employee = tipo puntero
func NewEmployee(id int, name string, vacation bool) *Employee {

// &Employee{...} crea un Employee, con el & se retorna el puntero

  return &Employee {
    id: id,
    name: name,
    vacation: vacation,
  }
}
```
uso:
```go
e := NewEmployee(1, "Seba", true)

// Go hace la desreferencia automáticamente (pero e es un puntero)
fmt.Println(e.name) // "Seba"
e.vacation = false

```
*e* es un puntero para acceder a struct tengo que hacer ```*e```

Lo siguiente, por ejemplo, es una manera de **copiar** un struct, ```:=``` crea una variable y le asigna una copia al struct que esta apuntando ```e```

```go
eCopia := *e  // Copia el valor de Employee, no el puntero
eCopia.name = "Otra persona"
fmt.Println(e.name) // Sigue siendo "Seba"

```