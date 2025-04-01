## Que es concurrencia
Concurrencia es la capacidad de un programa para hacer muchas cosas a la vez, o al menos parecer que las hace.
No necesariamente significa que se ejecuten al mismo tiempo (eso sería paralelismo), sino que se manejan varias tareas que progresan de forma independiente.

### Goroutines
Son funciones que se ejecutan de forma concurrente con el resto del programa.
```go
go miFuncion()
```

### Channels
Son la forma segura y sincronizada de comunicar goroutines entre sí.
```go
miCanal := make(chan string)
miCanal <- "Hola"       // enviar
mensaje := <-miCanal    // recibir

```

### Cuando usar que

* ¿Puedo hacer esto en paralelo? → uso goroutines
* ¿Cómo hago que se comuniquen o esperen entre sí? → uso channels
* ¿Quiero enviar resultados, errores, estados? → uso channels
* ¿Solo quiero esperar a que terminen? → uso channels o sync.WaitGroup

### ¿Cuándo prefiero sync.WaitGroup sobre channels?
Cuando no necesitás pasar datos, solo querés esperar que todas las goroutines terminen.

```go
var wg sync.WaitGroup
wg.Add(3)

go func() { defer wg.Done(); hacerAlgo() }()
go func() { defer wg.Done(); hacerAlgo() }()
go func() { defer wg.Done(); hacerAlgo() }()

wg.Wait()

```