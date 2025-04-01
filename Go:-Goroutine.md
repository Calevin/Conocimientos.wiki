Una goroutine es una función que se ejecuta de manera concurrente (en paralelo o intercalada) con otras. Son livianas (unos pocos KB) y gestionadas por el runtime de Go, no directamente por el sistema operativo como los threads.

```go
go miFuncion()
```

## ¿Cuándo usar goroutines?
* Consultas concurrentes a una API
* Procesamiento de tareas en segundo plano
* Cálculos paralelos
* Productores/consumidores con canales

### Coordinación con sync.WaitGroup

```go
import (
    "fmt"
    "sync"
)

func tarea(id int, wg *sync.WaitGroup) {
    defer wg.Done()
    fmt.Printf("Tarea %d ejecutándose\n", id)
}

func main() {
    var wg sync.WaitGroup

    for i := 1; i <= 3; i++ {
        wg.Add(1)
        go tarea(i, &wg)
    }

    wg.Wait()
    fmt.Println("Todas las tareas completadas")
}

```