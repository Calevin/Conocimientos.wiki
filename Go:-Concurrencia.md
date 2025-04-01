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