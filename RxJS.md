 Es un administrador de eventos asíncronos
## Links
* [RxJS Marbles](https://rxmarbles.com/)
* [RxJS Api List](https://rxjs-dev.firebaseapp.com/api)
* [RxJS Decision Tree](https://rxjs-dev.firebaseapp.com/operator-decision-tree)

## Conceptos
* Observable: Representación ("una idea") de una colección de valores o eventos futuros
* Observer: Colección de devoluciones de llamadas. Sabe como escuchar los valores entregados por el Observable 
* Subscription: Representación de la ejecución del observable
* Operators: Funciones puras (tipo programación funcional) que se aplica al flujo de datos
* Subject: Una forma de difundir (o multidifundir) un valor, es el que emite el evento, las suscripciones reciben los datos del subject
* Schedulers: Despachador centralizado, maneja la concurrencia y el envió de datos


*NOTA:* Subject es lo mas parecido a un EventMitter (que es un EventMitter?)

## Diferencias con JavaScript (vanilla / plain)
### Javasctript
```javascript
var button = document.getElementById('boton');

button.addEventListener('click', () => {
    console.log('se hizo click');
});
```
### RxJS
 
```javascript
var buttonRx = document.getElementById('botonRx');
// fromEvent Observable propio de RxJS
var eventoClick = fromEvent(buttonRx, 'click');

// Lo siguiente puede pasar a futuro:
fromEvent.subscribe(
    () => {
        console.log('se hizo click');
    }
)
```

## Observable
### Funciones
* next: Recibe un valor futuro
* error: Recibe un error
* complete: "Mata" el objeto (no recibe valor)
```javascript
const miObs = new Observable.create({
  next:(nuevoValor) => {
    if(!isNan(nuevoValor)) {
      return nuevoValor * 100;
    }
  },
  error:(err) => {
    console.log(err);
  },
  complete:( ) => {
    // LIBERAR RECURSOS O ETC...
  },
})
```

### Ciclo de vida:
* Creación
* Subscripción
* Ejecución
* Cancelación

### Creacion
```javascript
import { Observable } from 'rxjs';

var miObservable = Observable.create(function subscribe(observer) {
  var intervalo = 1000;
 
  var id = setInterval( () => {
    // next = enviar el valor siguiente;
    observer.next('Aprendiendo RXJS');     
  }, intervalo);
});
```