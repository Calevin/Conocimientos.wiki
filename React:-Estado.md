El estado en React.js es una herramienta que permite manejar y almacenar información susceptible a cambios por las interacciones de los usuarios. Gracias a useState, podemos crear y actualizar tantos estados como necesitamos en nuestra aplicación. Es relevante mencionar que:
* El estado es inmutable, lo cual significa que no podemos actualizarlo directamente. Necesitamos una función actualizadora proporcionada por React.js que garantice el manejo correcto de su actualización.
* Al crear un estado, lo representamos por un array, donde el primer elemento es el estado mismo y el segundo es el actualizador del estado.
* Podemos dar un valor inicial al estado, como un string vacío, null, o cualquier tipo de dato que esperemos trabajar desde el inicio.

Ejemplo
```jsx
import React, { useState } from 'react';

// Creación de un estado para un input de búsqueda
const [searchValue, setSearchValue] = useState('');

// Conexión del estado con el valor de un input
<input 
  value={searchValue} 
  onChange={(event) => setSearchValue(event.target.value)} 
/>
```