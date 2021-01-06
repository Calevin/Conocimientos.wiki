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
### Comparación con promesas (JS EM6)
* Trabajan con un flujo continuo de datos
* Al fallar puedes ejecutar comandos y reintentar 
* Se puede encadenar operadores adicionales (map, forEach, reduce, filter, etc)
* Existen otros operadores potentes comos el retry o el replay
* Pueden ser creados desde otras fuentes, como eventos
* Son funciones a las cuales podemos suscribirnos en multiples lugares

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
## Ejemplo
```typescript
import { combineLatest, of } from 'rxjs'; 
import { map, tap, switchMap, filter } from 'rxjs/operators';

const gets = [
  { id: 1, txt: 'uno'},
  { id: 2, txt: 'dos'},
  { id: 3, txt: 'tres'},
  { id: 4, txt: 'cuatro', otra: 'cosa'}
];

const allDataObs = [];

gets.forEach( obsData => {
  // of genera un observable de lo que se mande por parametro
  allDataObs.push(of(obsData)); 
});

function mergeAllObservables(listaObs){
  // Los 3 puntos itera todos lo datos del array, simil forEach
  // combineLatest es un observable que se subscribe a otros  observables para combinarlos
  console.log('antes del combine ', ...listaObs);
  return combineLatest(...listaObs)
  // el Pipe permite crear observables a partir de operaciones existentes
  // los operators son observables:
  // * con funcionalidad exclusiva
  // * permiten generar funcionalidad por fuera de la suscripcion
  // * se susbriben y destruyen por si mismos
          .pipe(
            // peak de java, sirve para ver el dato sin modificarlo
            tap(x => console.log('tap ', x)),
            // switchMap permite generar distintos tipos de datos con un "map"
            switchMap(allData => {
              const combined = [];
              // se combierte en unico array
              combined.push([].concat(...allData));
              return of(combined[0]);
            }),
            map( j => {
              j.push({ id: 5, txt: 'cinco'})
              return j;
            }),
            tap(d => {
              console.log('tap 2 ', d);
              console.log('data.length ', d.length );
              }),
            filter( data => data.length < 1),
            tap(d => console.log('tap 3 ', d))
          )
}

const obs = mergeAllObservables(allDataObs);

obs.subscribe(
  x => console.log('subscribe ', x)
);

/*
const source = of('World').pipe(
  map(x => `Hello ${x}!`)
);

source.subscribe( coso => console.log('consola ', coso));
*/
```