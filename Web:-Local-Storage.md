Local Storage es una API del navegador que permite almacenar datos de manera persistente. Esto significa que la información guardada no se pierde incluso si se cierra la pestaña, el navegador o el computador. Cuando volvamos a abrir la aplicación, los datos estarán allí. 

Local Storage solo almacena cadenas de texto. Necesitamos convertir objetos y arrays a strings antes de almacenarlos. Se usa ``` JSON.stringify``` para convertir estructuras complejas a string y ```JSON.parse``` para recuperar los datos almacenados.

### Metodos
* getItem: Permite leer los datos almacenados utilizando el nombre del item.
* setItem: Guarda o actualiza un item en Local Storage.
* removeItem: Borra un item específico del almacenamiento.

```js
// Guardar datos en Local Storage
const todos = [{ task: 'Cortar cebolla' }, { task: 'Cortar tomate' }];
localStorage.setItem('todos-version1', JSON.stringify(todos));

// Recuperar datos de Local Storage
const storedTodos = JSON.parse(localStorage.getItem('todos-version1'));
console.log(storedTodos);
```