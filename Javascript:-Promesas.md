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
```