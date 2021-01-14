## Callback
 Una funcion callback es una función que es pasada como argumento a otra funcion, para ser llamada(called back) en otro momento.
La función que recibe como argumento otras funciones es denominada funcion de orden superior (higher-order function), esta contiene la logica correspondiente para ejecutar adecuadamente la funcion callback.

En el siguiente codigo
```javascript
// setTimeout es una higher-order function y console.log es una callback function 
setTimeout(function(){
	console.log('Hello');
}, 
```

 Es un tipo de Inversion de Control

_Consider a classic use of JavaScript handling a click event in the web browser. By using Inversion of Control, the program can delegate some responsibility to the browser. Instead of having to check if a click event has happened periodically, a piece of JavaScript code can be given to the browser to run after the event occurs. This coding is usually referred to as a callback function. Notice that the developer does not have a firm idea of what order the code will run in before it is executed. The order is dependent on when the user clicks on an element on the page._

https://blog.weatherops.com/making-use-of-inversion-of-control-in-javascript

### Callback Hell
Los callback Hell se dan cuando empiezo a pasar una función como parámetro que a su vez llama a otra función como parámetro, y así hasta n.
Una estrategia para trabajar con estas estructuras lógicas tan monolíticas es usar estructuras de control y funciones recursivas.

Las funciones recursivas se llaman así mismas y mediante la estructura de control le digo cuantas veces voy a necesitar llamar la función así misma

## Promesas
 Las promesas son una sintaxis mas elegante y legible de realizar callbacks, creando así un código mucho más escalable y entendible para todas las personas.

 Una promesa al final no deja de ser un callback, solo que, con la novedad de tener estados, las promesas cuentan con 3 estados, resuelta, en progreso y en fallo.

 Para utilizar una promesa solo debemos de instanciar una, la cual recibe dos parámetros: resolve y reject.

 Utilizamos **resolve** para retornar el valor deseado cuando una función se ejecute y utilizamos **reject** para cuando una función retorna un valor no deseado.
```javascript
New Promise( (resolve, reject) => {
    // … code
    If(code === true){
        resolve(correctValue);
    } else {
        reject(new Error('Error'));
    }
});
```

 Para poder obtener los valores que retorna una función debemos utilizar su propiedad ```.then```, esta propiedad es una función que recibe un callback el cual tendrá como parámetro el valor retornado con ```resolve```.

 La propiedad ```.catch``` es un callback que recibe como parámetro el error ocurrido en caso de haber sucedió uno.
```javascript
miPromesa('Parametro')
    .then( data => console.log(data) )
    .catch( err => console.log(err) );
```

## Async/Await
 Async y Await nos permite definir una función de forma explícita como asíncrona y esperar a que la función termine. No estará bloqueando el hilo principal, pues estará esperando a que se resuelva con el event loop
```javascript
// La palabra async  la convierte inmediatamente en asíncrona.
async function hola(nombre) {
    return new Promise(function (resolve, reject) {
        setTimeout(function () {
            console.log('Hola, '+ nombre);
            resolve(nombre);
        }, 1500);
    });
}


// Await solo es válido dentro de una función asíncrona.
async function main() {
    let nombre = await hola('Alejandro');
    await hablar();
    hablar(); // Para hacer que se ejecute en segundo plano no debe existir el await
    console.log('Termina el proceso');
}

// Esto nos permitirá saber si nuestra función se está ejecutanod de forma asíncrona.
console.log('Empezamos el proceso');
main();
console.log('Va a ser la segunda instrucción')
```

## Comparando callback vs promesas vs async/await
 Usando **Callbacks** (se anidan 3 fetchData, callbacks hell)
```javascript
// primera llamada: buscamos la lista de personajes
fetchData(API, (error1, data1) => {
    // si hubo error, lo retornamos
    if(error1) return console.error(error1);

    // Segunda llamada: buscamos en la api el id de Rick
    fetchData(API + data1.results[0].id, (error2, data2) => {

      // si hubo error, lo retornamos
      if(error2) return console.error(error2);

      // Tercera llamada: a la api que contiene su dimension
      fetchData(data2.origin.url, (error3, data3) => {

        // si hubo error, lo retornamos
        if(error3) return console.error(error3);
        
        // mostramos los resultados
        console.log('RESULTADOS:');
        console.log('COUNT: ', data1.info.count);
        console.log('NAME: ', data2.name);
        console.log('DIMENSION: ', data3.dimension);
      });
    });
  });
```
 Usando **promesas**, mismo resultado, código mas limpio:
```javascript
fetchData(API)
    .then(data => {
        console.log('COUNT: ', data.info.count);
        return fetchData(`${API}${data.results[0].id}`);
    })
    .then(data2 => {
        console.log('NAME: ', data2.name);
        return fetchData(data2.origin.url);
    })
    .then(data3 => {
        console.log('DIMENSION: ', data3.dimension);
    })
    .catch(err => console.error(err));
```
 Usando **async y await**
```javascript
const fetchData = require('../util/fetchData')
const API = 'https://rickandmortyapi.com/api/character/'

const getFromApi = async () => {
  const data1 = await fetchData(API)
  const { count } = data1.info
  const { id } = data1.results[0]

  const data2 = await fetchData(`${API}/${id}`)
  const { name } = data2
  const { url } = data2.origin

  const data3 = await fetchData(url)
  const { dimension } = data3

  console.log(count)
  console.log(name)
  console.log(dimension)
}

getFromApi();
```

# Ventajas y desventajas
## Callbacks
### Ventajas
* Simpleza: Nos permite disponer de una sintaxis fácil de entender y comprender qué sucederá al ser ejecutada.
* Compatibilidad: Los Callbacks son funciones que no necesitan convertir tu código con un polyfill para que funcionen con todos los navegadores modernos o versiones anteriores.
### Desventajas
* Disponen de una estructura que puede llegar a ser robusta, más cuando anidamos llamadas a otras funciones, su flujo se puede volver
poco intuitivo lo cual nos hará no comprender claramente su estructura.
* Manejo de Errores, con los Callbacks no tenemos un camino claro para manejar los errores lo cual se traduce en problemas a la hora de manejar la lógica de nuestro programa.

## Promesas
### Ventajas
* Flujo fluido: Con las promesas podemos manejar un flujo complejos, anidar llamadas y tener una sintaxis clara que nos permite entender nuestro programa o la lógica que implica su uso.
* Manejo de Errores: Las promesas nos proporcionan un forma clara de manejar errores, una sintaxis sencilla y una forma de entender qué sucederá cuando sean ejecutadas.

### Desventajas
* PolyFill: Las promesas no son compatibles con todos los navegadores, si bien los navegadores modernos pueden interpretar sin problema alguno, navegadores como internet explorer 11 necesitan transpilar el código para que funcionen correctamente.

## Async/Await
### Ventajas
* Sintaxis: Tienen una sintaxis muy simple y clara de leer, lo que nos permite entender de forma muy sencilla su funcionamiento.
* Try/catch: Podemos utilizar try/catch para el manejo de errores con lo cual podemos manejar una sintaxis clara para el manejo de los errores.
### Desventajas
* Polyfill: Como las promesas, Async/Await aún no tienen toda la compatibilidad con los navegadores viejos, por lo cual necesitamos transpilar nuestro código para utilizarlos en cualquier navegador.

## Error First Callbacks
 Error First Callbacks es un patrón que define que en un callback el primer parámetro siempre es el error
```javascript
function asincrona(callback) {
    setTimeout(function() {
        try {
            let a = 3 + z;
            callback(null, a);
        } catch (e) {
            callback(e);
        }
    }, 1000);
}

// Llamada a la funcion
asincrona(function (err, dato) {
    if (err) {
        console.error('Tenemos un error');
        console.error(err);
        return false;    
        // throw err;
        // ESTO NO SE PUEDE HACER 
        // ESTAMOS EN UN CALLBACK QUE SE VA A EJECUTAR EN UNA FUNCION ASYNC
        // setTimeout
        // los throw no funcionan con callbacks asincronos 

    }

    console.log('todo ha ido bien, mi data es', dato);
})
```
[Documentacion Error-first callbacks](https://nodejs.org/api/errors.html#errors_error_first_callbacks)