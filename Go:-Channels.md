Un channel (canal) es un tipo de dato que permite comunicación segura entre goroutines. Podés enviar y recibir valores entre distintos hilos de ejecución (goroutines) sin tener que usar locks o mutexes.

```go
package main

import "fmt"

func main() {
    ch := make(chan string) // creamos un canal de strings

    go func() {
        ch <- "Hola desde la goroutine" // enviamos al canal
    }()

    mensaje := <-ch // recibimos desde el canal
    fmt.Println(mensaje)
}

```

## Canales son bloqueantes
* Si una goroutine envía, se bloquea hasta que otra reciba.
* Si una goroutine recibe, se bloquea hasta que otra envíe.

Esto permite sincronización natural sin locks

```go
package main

import "fmt"

func enviarNumeros(ch chan int) {
    for i := 1; i <= 3; i++ {
        ch <- i
    }
    close(ch) // cerramos el canal cuando ya no se va a enviar más
}

func main() {
    ch := make(chan int)

    go enviarNumeros(ch)

    for num := range ch { // recibe hasta que el canal se cierre
        fmt.Println(num)
    }
}

```

### ¿Qué pasa si no se usa goroutines?
```go
func main() {
    ch := make(chan int)
    ch <- 1 // ⚠️ se bloquea para siempre, porque nadie lo recibe
}
```

Siempre se usa _go_ cuando se va a enviar/recibir asincrónicamente.