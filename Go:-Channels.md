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

