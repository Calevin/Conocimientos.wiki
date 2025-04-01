### Cuando usar que

* ¿Puedo hacer esto en paralelo? → uso goroutines
* ¿Cómo hago que se comuniquen o esperen entre sí? → uso channels
* ¿Quiero enviar resultados, errores, estados? → uso channels
* ¿Solo quiero esperar a que terminen? → uso channels o sync.WaitGroup

