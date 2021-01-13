## Tipos de declaraciones
**Si se asigna una variable dentro de una función sin las palabras reservadas será una variable global.**

**Es una mala práctica crear una variable sin las palabras reservadas: var, let y const.**

### Var
Con ```var``` podemos re-declarar una variable por lo que es una mala práctica su uso.

### Let
El uso de let controla que no se pueda re-declarar una variable del mismo block scope pero si permite reasignar un valor.

### Const

Las variables declaradas con la palabra reservada const no pueden ser re-declaradas o reasignadas. Pero su valor puede ser mutado.

Por ejemplo: Tenemos un array declarado con const. Podemos agregar o eliminar elementos del arreglo usando métodos como push() o pop().

Otro ejemplo sería declarar un objeto literal con const. Podemos añadir nuevas propiedades o modificar el valor de sus propiedades.

## Scope

* Scope: Es el alcance que va a tener una variable dentro del código.

* Global Scope : No están dentro de funciones o bloques, por lo tanto se puede acceder a ellas de manera global.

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

## Closure
```javascript
const moneyBox = () => {
    let saveCoins = 0;
    const countCoins = (coins) => {
        saveCoins += coins;
        console.log(`MoneyBox: ${saveCoins}`);
    }

    return countCoins;
};

let myMoneyBox = moneyBox();

myMoneyBox(4);

myMoneyBox(6);

myMoneyBox(10);
```

 **Closure es la combinación de una función y el ámbito léxico donde ha sido declarada dicha función (el Closure recuerda en el ámbito que a sido creado)**
 Una clausura permite acceder al ámbito de una función exterior desde una función interior. En JavaScript, las clausuras se crean cada vez que una función es creada.

### Ámbito léxico en closures

El ámbito léxico es cuando las funciones se ejecutan utilizando la cadena del alcance donde estaban vigente en su momento.

Esto significa que podemos acceder al valor "count" dentro de la función porque es el alcance donde está asignado.
```javascript
const buildCount = i => {
    console.log('iniciando buildCount');

    let count = i;
    const displayCount = () => {
      console.log('anonima', count++);
    };
    return displayCount;
  };
  
  const myCount = buildCount(1);
  myCount(); // 1
  myCount(); // 2
  myCount(); // 3
  
  const myOtherCount = buildCount(10);
  myOtherCount(); // 10
  myOtherCount(); // 11
```
 Resultado:
```
iniciando buildCount
anonima 1
anonima 2
anonima 3
iniciando buildCount
anonima 10
anonima 11
```

### Cómo crear variables privadas con closures
```javascript
const person = () => {
  let saveName = "Name";
  return {
    getName: () => saveName,
    setName: (name) => {
      saveName = name;
    },
  };
};

const newPerson = person();
console.log(newPerson.getName());
newPerson.setName('Edward');
console.log(newPerson.getName());
```