## El Problema que los Hooks Buscan Resolver (Contexto Histórico):
Antes de los Hooks, si querías que un componente de React tuviera su propio "estado" (datos que cambian con el tiempo, como un contador, un texto en un input, o datos traídos de una API) o que interactuara con el ciclo de vida de React (acciones al montar, actualizar o desmontar el componente), tenías que escribir un "componente de clase".

Los componentes de clase tenían algunas desventajas:

1. **Demasiada "boilerplate" (código repetitivo)**: Requiere más sintaxis (```class, extends Component, constructor, super(), this, render()```, etc.).
2. **Confusión con ```this```**: El contexto de ```this`` en JavaScript puede ser complicado y a menudo requiere hacer ```bind``` de los métodos.
3. **Dificultad para reutilizar lógica con estado**: Compartir lógica entre componentes era complicado. Se usaban patrones como "render props" o "Higher-Order Components" (HOCs), que a menudo resultaban en un anidamiento de componentes (conocido como "wrapper hell") que era difícil de leer y mantener.
4. **Lógica dispersa en el ciclo de vida**: La lógica relacionada con una característica (ej. la carga de datos) a menudo se dividía en varios métodos del ciclo de vida (componentDidMount para la carga inicial, componentDidUpdate para actualizaciones, componentWillUnmount para limpiar). Esto hacía difícil entender el flujo completo de una característica.

## ¿Qué son los Hooks?
Los Hooks son **funciones especiales** que te permiten _"engancharte"_ (de ahí el nombre "hook") a las características de estado y ciclo de vida de React **desde componentes de función**.

En palabras más simples:

* Son funciones de JavaScript normales.
* **Permiten usar estado y otras características de React SIN escribir una clase**. Esto significa que ahora se puede escribir la mayoría (si no todos) los componentes como simples funciones de JavaScript, lo que los hace más concisos y fáciles de leer.

###  Beneficios Clave de los Hooks:
1. **Reutilización de Lógica con Estado**: Este es el beneficio más grande. Los Hooks te permiten extraer lógica con estado de un componente para que pueda ser probada y reutilizada de forma independiente en otros componentes, sin afectar la jerarquía de tu árbol de componentes.
2. **Componentes Más Simples y Legibles**: Los componentes de función son más directos. No hay ```this```, no hay constructores, ni métodos de ciclo de vida complejos.
3. **Separación de Intereses**: Puedes agrupar la lógica relacionada en un solo Hook, en lugar de dispersarla entre los métodos del ciclo de vida. Por ejemplo, toda la lógica de suscripción de datos puede estar en un solo ```useEffect```.
3. **Evita la confusión con ```this```**: Al usar funciones, el problema del contexto de ```this``` desaparece por completo.

## Los Hooks Más Comunes (y algunos ejemplos):
1. ```useState```
* Propósito: Añade estado a un componente de función.
* Cómo funciona: Declara una variable de estado. Recibe el valor inicial del estado y devuelve un array con dos elementos: el valor actual del estado y una función para actualizarlo.
* Equivalente en clase: ```this.state``` y ```this.setState()```.
* Ejemplo
```typescript
import React, { useState } from 'react';

function Contador() {
  const [count, setCount] = useState(0); // count = 0, setCount es la función para actualizarlo

  return (
    <div>
      <p>Has clickeado {count} veces</p>
      <button onClick={() => setCount(count + 1)}>
        Incrementar
      </button>
    </div>
  );
}
```

