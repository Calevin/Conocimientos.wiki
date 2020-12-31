# Javascript: Promesas
 Sirven para ejecutar un codigo sin bloquear el hilo de la aplicacion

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
