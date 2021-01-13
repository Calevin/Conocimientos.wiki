## Callback
 Es una función que al crearla le pasamos como parámetro otra función 

 Es un tipo de Inversion de Control

_Consider a classic use of JavaScript handling a click event in the web browser. By using Inversion of Control, the program can delegate some responsibility to the browser. Instead of having to check if a click event has happened periodically, a piece of JavaScript code can be given to the browser to run after the event occurs. This coding is usually referred to as a callback function. Notice that the developer does not have a firm idea of what order the code will run in before it is executed. The order is dependent on when the user clicks on an element on the page._

https://blog.weatherops.com/making-use-of-inversion-of-control-in-javascript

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