El estado en React.js es una herramienta que permite manejar y almacenar información susceptible a cambios por las interacciones de los usuarios. Gracias a useState, podemos crear y actualizar tantos estados como necesitamos en nuestra aplicación. Es relevante mencionar que:
* El estado es inmutable, lo cual significa que no podemos actualizarlo directamente. Necesitamos una función actualizadora proporcionada por React.js que garantice el manejo correcto de su actualización.
* Al crear un estado, lo representamos por un array, donde el primer elemento es el estado mismo y el segundo es el actualizador del estado.
* Podemos dar un valor inicial al estado, como un string vacío, null, o cualquier tipo de dato que esperemos trabajar desde el inicio.

Ejemplo
```jsx
import React, { useState } from 'react';

// Creación de un estado para un input de búsqueda
// El hook useState retorna una array con dos posiciones
// El primero valor del estado y el segundo su actualizador (por convención empieza por set).
const [searchValue, setSearchValue] = useState('');

// Conexión del estado con el valor de un input
<input 
  value={searchValue} 
  onChange={(event) => setSearchValue(event.target.value)} 
/>
```

Cada vez que un estado cambia, React.js automáticamente vuelve a renderizar el componente que lo contiene. De esta forma, garantizamos que la interfaz de usuario esté siempre actualizada con la información más reciente. Esto es posible gracias a que cada tiempo que se actualiza el estado, React dispara un re-render, actualizando solamente las partes del DOM que lo requieren.

### Ventajas
React.js mejora su eficiencia mediante el uso de un virtual DOM que actúa como una representación en memoria del DOM real:
* Optimización de cambios: Los cambios se aplican primero al virtual DOM. Solo cuando se detectan diferencias relevantes en este, se actualizan las partes específicas del DOM real.
* Renderizado eficiente: Evita el re-renderizado completo de la aplicación, mejorando el desempeño y la velocidad de respuesta de la interfaz.

### Principio de máxima cercanía a la relevancia
el estado debe estar lo más cercano posible al lugar donde se utiliza y actualiza. Esto significa que si un estado es compartido por múltiples componentes, debe ubicarse en el componente padre más cercano que englobe todos esos componentes requeridos.

Además, es recomendable separar los componentes en:
* Stateful: componentes que manejan su propio estado.
* Stateless: componentes que solo reciben props y se encargan de la interfaz de usuario.
