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

2. ```useEffect```
* **Propósito**: Permite realizar "efectos secundarios" (side effects) en componentes de función. Un efecto secundario es cualquier interacción con el "mundo exterior" de React, como:
> * Carga de datos de una API.
> * Suscripciones a eventos externos.
> * Manipulación directa del DOM.
> * Timers (```setTimeout```, ```setInterval```).

* **Cómo funciona**: Se ejecuta después de cada renderizado del componente (por defecto). Puedes controlar cuándo se ejecuta pasándole un array de dependencias. También puede retornar una función de limpieza.
* **Equivalente en clase**: ```componentDidMount, componentDidUpdate, componentWillUnmount```.
* **Ejemplo:**
```typescript
import React, { useState, useEffect } from 'react';

function SaludoPersonalizado({ nombre }: { nombre: string }) {
  useEffect(() => {
    // Este efecto se ejecuta después de cada renderizado
    console.log(`¡Hola, ${nombre}!`);

    // Opcional: función de limpieza que se ejecuta al desmontar el componente
    // o antes de que el efecto se re-ejecute por un cambio en las dependencias
    return () => {
      console.log(`¡Adiós, ${nombre}!`);
    };
  }, [nombre]); // El efecto se re-ejecuta solo si 'nombre' cambia

  return <h1>Bienvenido, {nombre}</h1>;
}
```

3. ```useContext```
* **Propósito:** Permite acceder al contexto de React desde un componente de función. El Contexto es una forma de compartir datos entre componentes sin tener que pasarlos manualmente a través de props en cada nivel del árbol de componentes.
* **Equivalente en clase:** ```static contextType o <MyContext.Consumer>```.
* **Ejemplo:**
```typescript
// Imaginemos un Contexto para el tema de la app
import React, { useContext } from 'react';
const ThemeContext = React.createContext('light');

function BotonTematico() {
  const theme = useContext(ThemeContext); // Accedemos al valor del contexto

  return <button style={{ background: theme === 'dark' ? 'black' : 'white' }}>
           Mi Botón {theme}
         </button>;
}
```
4. ```useRef```
* **Propósito:** Crea una referencia mutable que persiste entre renders. Útil para acceder a elementos del DOM directamente o para almacenar cualquier valor que no necesite disparar un re-render cuando cambia (a diferencia de ```useState```).
* **Equivalente en clase:** ```React.createRef() o this.ref```.

5. ```useCallback``` y ```useMemo:```
* **Propósito:** Hooks de optimización de rendimiento. Ayudan a "memoizar" (recordar) funciones (```useCallback```) o valores (```useMemo```) para evitar que se recalculen innecesariamente en cada render si sus dependencias no han cambiado. Muy útiles para evitar re-renders de componentes hijos cuando se pasan props que son funciones o objetos.

## Hooks Personalizados (Custom Hooks):
Una de las características más potentes de los Hooks es la capacidad de crear tus propios Hooks. Un "Custom Hook" es simplemente una función de JavaScript cuyo nombre comienza con ```use``` (por convención, como ```useMiLogicaPersonalizada```) y que llama a otros Hooks (como ```useState, useEffect, etc```.) para encapsular lógica con estado.

* **Ejemplo de ```useMutation``` de ```react-relay```: Un ```useMutation``` es un Hook personalizado creado por el equipo de Relay. Internamente, utiliza los Hooks básicos de React (```useState, useEffect, useCallback```) para manejar toda la lógica compleja de enviar mutaciones **GraphQL**, manejar estados de carga y errores, y devolver la función para ejecutar la mutación.

## Las Reglas de los Hooks (¡Importante!):
Para que React pueda gestionar el estado de los Hooks correctamente, hay dos reglas estrictas que debes seguir:
1. **Solo llama Hooks en el nivel superior de un componente de función o de otro Hook personalizado.** No los llames dentro de bucles, condicionales, o funciones anidadas. React se basa en el orden en que se llaman los Hooks para saber a qué estado pertenecen.
2. **Solo llama Hooks desde componentes de función de React o desde otros Hooks personalizados.** No los llames desde funciones JavaScript regulares.

---

En resumen, los Hooks han simplificado enormemente el desarrollo de React, permitiendo escribir componentes más limpios, reutilizables y fáciles de entender, haciendo que la mayoría de tus componentes sean simplemente funciones. Esto ha sido un cambio de paradigma muy positivo en el ecosistema de React.