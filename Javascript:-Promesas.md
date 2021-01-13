## Caracteristicas
 Sirven para ejecutar un codigo sin bloquear el hilo de la aplicacion

## Comparación versus observables de RxJs:
 
* Trabajan con un unico flujo de datos
* Se usan con una unica data asincrona de respuesta
* No son simple de cancelar



## Ejemplo
```javascript
const promesa = new Promise( (resolve, reject) => {
  setTimeout( () => {
    resolve('Se termino el timeout');
  }, 1000);
});

promesa
  .then( mensaje => console.log( mensaje ))
  .catch( err => console.warn( err ));

const retirarDinero = ( montoRetirar: number): Promise<number> => {
  let dineroActual = 1000;

  return new Promise( (resolve, reject) => {
    if ( montoRetirar > dineroActual ) {
      reject('No hay fondo suficiente');
    } else {
      resolve( dineroActual  );
    }
  }
}

retirarDinero(500)
  .then( montoActual => console.log( montoActual) );
  .catch( err => console.warn( err ) );
```
### Ejecutar varias promesas
```javascript
Promise.all([promesaUno(), promesaDos()])
 .then( response => {
  console.log('Respuestas (es un arreglo)', response});
```