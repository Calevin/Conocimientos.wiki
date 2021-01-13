## Scope

* Scope: Es el alcance que va a tener una variable dentro del código.

* Global Scope : No están dentro de funciones o bloques, por lo tanto se puede acceder a ellas de manera global.

Con ```var``` podemos re-declarar una variable pero es una mala práctica. Mientras que con con ```let``` y ```const``` no podemos.

### Let
El uso de let controla que no se pueda re-declarar una variable del mismo block scope pero si permite reasignar un valor.

**Si se asigna una variable dentro de una función sin las palabras reservadas será una variable global.**

_Es una mala práctica crear una variable sin las palabras reservadas: var, let y const._

| Keyword           | const | let | var |
|-------------------|-------|-----|-----|
| global scope      | NO    | NO  | SI  |
| function scope    | SI    | SI  | SI  |
| block scope       | SI    | SI  | NO  |
| puede reasignarse | NO    | SI  | SI  |

### El Local Scope
 Se refiere a la variable o función que esta dentro de un bloque o función especifica. Solo se pueden acceder a ellas (ejecutar o llamar) dentro del entrono en donde conviven.

### El ámbito léxico
 Se refiere a que una función puede acceder a una función o variable fuera de ella. Cada nivel interno puede acceder a sus niveles externos hasta poder alcanzarlas. El interprete de JavaScript busca la definición de la variable de adentro para afuera, hasta que la encuentra. Si esta definida varias veces, usa la que este mas cerca. 
