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
Inicialización
```js
// Inicializamos los datos al cargar la aplicación
function loadInitialData() {
  let parsedTodos;
  const localStorageTodos = localStorage.getItem('todos-version1');
  
  if (!localStorageTodos) {
    parsedTodos = []; // Array vacío como estado inicial
    localStorage.setItem('todos-version1', JSON.stringify(parsedTodos));
  } else {
    parsedTodos = JSON.parse(localStorageTodos);
  }

  return parsedTodos;
}
```
Sincronización
```js
function saveTodos(newTodos) {
  // Actualizar el estado
  setTodos(newTodos);
  // Persistir en local storage
  localStorage.setItem('todos-version1', JSON.stringify(newTodos));
}
```

### React
Hay que evitar acceder a los valores del ```localStorage``` dentro de un componente, ya que es muy pesado cuanto rendimiento, se ejecuta sincronicamente en cada re-render. VER  "Custom Hooks"