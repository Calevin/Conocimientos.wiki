# ReactiveX
 An API for asynchronous programming with observable streams
## 
## [RxJs](https://github.com/ReactiveX/rxjs)
 Provee funciones utilitarias para la creación y el manejo de observables, usos:
* Convertir codigo existente asincrono en observables
* Iterar sobre los valores en un flujo de datos
* Mapear valores a diferentes tipos
* Filtrar flujos de datos
* Combinar múltiples flujos de datos

```javascript
import { from } from 'rxjs';

const datos = from(fetch('/api/endpoint'));

datos.subscribe({
  next(respuesta) => { console.log(respuesta); },
  error(err) { console.log('Error: ' + err ); },
  complete() { console.log('Completado'); }
});
```


```javascript
import { of } from 'rxjs';
import { map } from 'rxjs/operators';

const numeros = of(1, 2, 3);

const cuadrados = numeros.pipe(
  map(( val: number) => val * val)
);

cuadrados.subscribe(x => console.log(x));


```