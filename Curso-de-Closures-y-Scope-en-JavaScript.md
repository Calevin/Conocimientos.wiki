## Scope

* Scope: Es el alcance que va a tener una variable dentro del código.

*Global Scope : No están dentro de funciones o bloques, por lo tanto se puede acceder a ellas de manera global.

Con ```var``` podemos re-asignar una variable pero es una mala práctica. Mientras que con con ```let``` y ```const``` no podemos.

### Let
El uso de let controla que no se pueda redeclarar una variable del mismo block scope pero si permite reasignar un valor.

**Si se asigna una variable dentro de una función sin las palabras reservadas será una variable global.**
_Es una mala práctica crear una variable sin las palabras reservadas: var, let y const._
_La doble declaración de una variable también es una mala práctica._


| Keyword           | const | let | var |
|-------------------|-------|-----|-----|
| global scope      | NO    | NO  | SI  |
| function scope    | SI    | SI  | SI  |
| block scope       | SI    | SI  | NO  |
| puede reasignarse | NO    | SI  | SI  |
