# JavaScript (Básico)
* Interpretado? compilación intermedio por parte del motor
* POO
* Debilmente tipado 
```Javascript
4 + "7"; // 47
4 * "7"; // 28
2 + true; // 3
false - 3; // -3
```
* Dinamico: corre directamente en el runtime.

#### ¿Cómo nace Javascript?
Nace con la necesidad de generar dinamismo en las páginas web y que a su vez los usuarios y las empresas pudieran interactuar unos con otros.

#### Forwards
 Ser compatible con versiones futuras significa que incluir una adición al lenguaje en un programa no causaría que se rompa si se ejecuta en un montor JS anterior. **JS no es compatible con versiones futuras**

#### Backwards
 Ser compatible con versiones anteriores significa que cuando se acepta como JS valido, no un habrá cambio futuro que haga que el codigo deje de funcionar.

## ¿Por qué JavaScript?
* JavaScript tiene una comunidad enorme de desarrolladores que te pueden ir ayudando a generar diferentes cosas.

* Si solo estuvieras interesado en trabajar aplicaciones web tienes muchos frameworks y librerías construidas en JavaScript que te van a ayudar a hacer proyectos de forma mucho mas rápida, eficiente y robusta (Angular, View, React,entre otros)

* Si no quieres trabajar solo en aplicaciones Web puedes utilizar JavaScript con un framework que se llama React Native para poder construir aplicaciones nativas como Android y IOS.

* Puedes construir aplicaciones de escritorio con JavaScript, usando un framework llamado Electron, pueden correr en Mac o Windows.

* También puedes trabajar en la parte del Back-end o **IOT **(Internet Od Things) es un concepto que se refiere a una interconexion digital de objetos cotidianos con Internet. Esto con un Framework llamado NodeJS, el cual es un entorno de ejecución de JavaScript que corre directamente en el Back-end.

## Elementos de un Lenguaje de Programación: Variables, Funciones y Sintaxis
Existen 2 componentes principales en JS
* **Valores o Datos**: Almacenan informacion 
* **Funciones**: realizan acciones con la informacion.
### Tipos Primitivos
#### Valores primitivos:

* Number = valor tipo entero
* String = valor de cadena o texto,
* Boolean = True or false,
* Null, Undefined = Empty value, valores reservados (placeholder)

#### Valores NO primitivos (OBJETO)
* Tipos predefinidos por JS: Date, RegEx, Error
* Tipos definidos por dev: Funciones simples, clases
```Javascript
Valor tipo persona { }: { name: "Seba"}
```
* Arrays: Serie de elementos o formacion tipo vector/matriz
```Javascript
Array [ ] : [1,2,3] //[1,2,3] (son valores primitivos)
```
* Objetos especiales: Objeto global, Objeto prototipo, Otros...

## Variables
Representacion de algun lugar en memoria que vamos a reservar para guardar un valor

Dentro de JavaScript tenemos tres formas de declarar una variable las cuales son: var, const y let.

### var 
Era la forma en que se declaraban las variables hasta ECMAScript 5. Casi ya no se usa porque es de forma global y tiene las siguientes características:

* Se puede reinicializar: osea todas las variables se inicializan, por ejemplo:
* Se puede reasignar: osea la variable ya inicializada le reasignamos otro valor por ejemplo: inicializamos la variable: 
* Su alcance es función global: osea inicializamos la variable, pero la podemos llamar desde cualquier bloque (una llave abierta y una cerrada {}) pero hay que tener mucho cuidado con ello ya que puede haber peligro, **no es recomendable usar VAR**.

_const y let es la forma en que se declaran las variables a partir de ECMAScript 6,_

### const
sirve para declarar variables que nunca van a ser modificadas:

* No se puede reinicilizar
* No se pude re asignar: una vez que la hayamos inicializado no la podemos reasignar solo con su nombre
* No es inmutable: osea no puede cambiar con objetos:

### let
Son variables que pueden ser modificadas, se pueden cambiar:

* Se puede reasignar: Osea la variable ya inicializada le reasignamos otro valor por ejemplo
* Su contexto es de bloque: Solo funciona dentro de un bloque {}, fuera de ello no.

## Funciones
Conjunto de sentencias. Existen 2 tipos de funciones
* Declarativas
* De expresión

 Caracteristicas:
* Ambas pueden llevar parámetros, que son los datos que necesitan para ejecutarse.
* Cada parámetro va separado por una coma.
* Cada instrucción que tenga la función debe terminar con ; .
### Funciones Declarativas (function declaration / function statement)
Usan la palabra reservada **function**. Las funciones declarativas tienen la siguiente sintaxis:
```
function <Nombre de la función> (<Parámetros de la función>) {<Instrucciones>}
```
EJEMPLO:
```Javascript
function suma (a,b) {
    return a+b;
}
```
### Funciones De Expresión (function expression / funciones anónimas)
Las funciones de expresión son aquellas que guardamos en una variable, por lo tanto, no es necesario nombrarlas y tienen la siguiente sintaxis:
```
var <Nombre de la variable> = function(<Parametros>){<Instrucciones>}
```
EJEMPLO:
```Javascript
var suma = function(a, b){ return a+b; }
```

### Diferencias
A las funciones declarativas se les aplica **hoisting**, y a la expresión de función, no. Ya que el hoisting solo se aplica en las palabras reservadas var y function.

Lo que quiere decir que con las funciones declarativas, podemos mandar llamar la función antes de que ésta sea declarada, y con la expresión de función, no, tendríamos que declararla primero, y después mandarla llamar.

#### Hoisting
_las declaraciones de variables y funciones son asignadas en memoria durante la fase de compilación_ 
```Javascript
var x = 5;

(function () {
    console.log("x:", x); // no obtenemos '5' sino 'undefined'
    var x = 10;
    console.log("x:", x); // 10
}());
```
Se "traduce" al compilarse como:
```Javascript
var x = 5;

(function () {
    var x; // Se elevo la declaración
    console.log("x:", x); // undefined
    x = 10;
    console.log("x:", x); // 10
}());
```
_JavaScript sólo utiliza el hoisting en declaraciones, no inicializaciones_

_el hoisting solo pasa en ECMA5 o -_
_el hoisting solo funciona con la forma antigua de definir variables a través de var. Pero no funciona con las nuevas palabras reservadas let y const_

[Hoisting](https://developer.mozilla.org/es/docs/Glossary/Hoisting)

[¿QUÉ ES EL HOISTING en JAVASCRIPT?](https://www.youtube.com/watch?v=uI6o97A4IrI)

_Los template strings nos permiten asignar valores dentro de un string. Ejemplo:_
```Javascript
`Hola ${variable}`
```

## Scope
 Alcance de las variables
 * Scope Global: todo, no puede acceser a cosas declaradas en scope local
 * Scope Local: sub-conjunto del todo

 [EL SCOPE en JAVASCRIPT](https://www.youtube.com/watch?v=s-7C09ymzK8)

 ## Coerción 
 Coerción es la forma en la que podemos cambiar un tipo de valor a otro, existen dos tipos de coerción:
* Coerción implícita = es cuando el lenguaje nos ayuda a cambiar el tipo de valor.
```Javascript
var a = 4 + "7";
typeof a;
//"string"
var b = 4 * "7";
typeof b;
//"number"
```
* Coerción explicita = es cuando obligamos a que cambie el tipo de valor.
```Javascript
var a = 20;
var b = a + "";
typeof a;
//"string"
var C = String(a);
typeof c;
//"string"
```

## Truthy y Falsy
```Javascript
//Ejemplos en los que Boolean devuelve Falso:
Boolean(); //false
Boolean(0); //false
Boolean(-1); //true
Boolean(null); //false
Boolean(NaN); //false
Boolean(undefined); //false
Boolean(false); //false
Boolean(""); //false

//Ejemplos en los que Boolean devuelve verdadero:
Boolean(1); //true para 1 o cualquier número diferente de cero (0)
Boolean("a"); //true para cualquier caracter o espacio en blanco en el string
Boolean([]); //true aunque el array esté vacío
Boolean({}); //true aunque el objeto esté vacío
Boolean(function(){}); //Cualquier función es verdadera también
```
[Falsy Mozilla](https://developer.mozilla.org/es/docs/Glossary/Falsy)

[Truthy Mozilla](https://developer.mozilla.org/es/docs/Glossary/Truthy)

## Asignación, Comparación y Aritméticos
```Javascript
//Operadores binarios (2 variables):
3 + 2//Suma
50 - 10// Resta
10 * 20//Multiplicación
20 / 2//División

"Sebastian " + "Calevin"//concatenación de strings

//Operadores unitarios (una variable):
!false//negación de la negación = true

//Operadores de asignación:
var a = 1; //Asignamos un valor a la variable

//Operadores para comparar:
3 == "3"; //Compara los valores y devuelve "true" en este caso

3 === "3"; //Compara y valida los tipos y valores. Devuelve "falso" en este caso

5 < 3//Compara y valida si el 5 es menor a 3
5 > 3//Compara y valida si el 5 es mayor a 3
5 <= 6//Compara y valida si el 5 es menor o igual al 6
5 >= 6//Compara y valida si el 5 es mayor o igual al 6

a && b //Valida si ambas variables son verdaderas para que se cumpla la condición
a || b //Aquí se cumple la condición si alguna de las dos variables es verdadera

var edad = 40
edad++ //Incrementa el valor en 1

edad += 2//Incrementa el valor por 2

//Ternario
condition ? true : false

var pregunta = prompt("Ingresa tu opción: piedra, papel o tijera "); 
var user = pregunta.toLowerCase();
var options = ["piedra", "papel", "tijera"];
var machine = options[Math.floor(Math.random() * 3)];


// let numero = 'a';
//con true los casos van a pasar 
switch (true) {
    case (user === machine):
        console.log('es un empate');
        break;
    case (machine === 'piedra' && user === 'papel'):
        console.log('Ganaste')
        break;
    case (machine === 'papel'  && user === 'tijera'):
        console.log('Ganaste')
        break;
    case (machine === 'tijera' && user === 'piedra'):
        console.log('Ganaste')
        break;
    default:
        console.log('¡Perdiste!');       
}
```

[Expressions and operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators)


## Array
Un Array es un tipo de estructura de datos, objeto. Puede guardar datos distintos dentro, guarda los datos en forma de lista.

 Operaciones:

* ```.length``` devuelve la longitud del array.
* ```.push()``` agrega elementos al final de array.
* ```.pop()``` elimina un elemento del array.
* ```.unshift()``` agrega un elemento al array, pero lo agrega en primer lugar.
* ```.shift()``` elimina el elemento que está en el inicio del array.
* ```.indexOf``` devuelve la posición de un elemento del array.
* ```.reverse()``` metodo que establece que el array invierte los elementos
* ```.sort()``` metodo para ordenar alfabeticamente los array con datos de tipo String

* ```.filter()``` nos permite filtrar solo los elementos que deseamos (según ciertos criterios) y devolverlos en un nuevo array.
* ```.map()``` crea un nuevo array con los resultados de la llamada a la función indicada aplicados a cada uno de sus elementos.

### Loops: For y For...of
Los bucles pueden ejecutar un bloque de código varias veces. JavaScript admite diferentes tipos de bucles:

* for: recorre un bloque de código varias veces
* for/in: recorre las propiedades de un objeto
* for/of: recorre los valores de un objeto iterable
* while: recorre un bloque de código mientras se cumple una condición específica
* do/while: también recorre un bloque de código mientras se cumple una condición específica

```Javascript
var letras = ["A", "B", "C"];

function leerLetra(letra) {
    console.log(`Letra: ${letra}`);
}

for(var i = 0; i < letras.length; i++){
    leerLetra(letras);
}
```

### While y DO While

```Javascript
var estudiantes = ["Maria", "Sergio", "Rosa", "Daniel"];

functionsaludarEstudiante(estudiante) {
    console.log(`Hola ${estudiante}`);
}

var i = 0;

//do-while
do {
    saludarEstudiante(estudiantes[i]);
    i++;
} while (i < estudiantes.length)

//while
while (estudiantes.length > 0) {
    var estudiante = estudiantes.shift();
    saludarEstudiante(estudiante);
}

```


### Trabajo con Arrays
_no modifican el array original, generan un nuevo array_
```Javascript
var articulos = [
	{ nombre: 'telefono', precio: 1000 },
	{ nombre: 'PC', precio: 1500 },
	{ nombre: 'Servidor', precio: 2000 },
	{ nombre: 'teclado', precio: 100 },
	{ nombre: 'mouse', precio: 70 },
	{ nombre: 'monitor', precio: 30000 },
];

```
#### Método Filter
 Devuelve todos los elementos del array que cumplan con la condición dada
```Javascript
var articulosFiltrados = articulos.filter(function(articulo) {
	return articulo.precio <= 500;
});
```
#### Método Map
```Javascript
var nombreArticulos = articulos.map(function(articulo) {
	return articulo.nombre;
});

// ["telefono", "PC", "Servidor"]
```
#### Método Find
Devuelve el primer elemento del array que cumpla con la condición dada
```Javascript
var conPrecio2k = articulos.find(function(articulo){
    return articulo.precio === 2000;
});
```
#### Método For Each
itera todo el arreglo
```Javascript
articulos.forEach(function(articulo){
      console.log(articulo.nombre);
});
```
#### Método Some
Comprueba si al menos un elemento del array cumple con la condición que le damos, devuelve un booleano
```Javascript
var hayTeclado = articulos.some(function(articulo){
    return articulo.nombre === "teclado";
}
```
#### Método 
```Javascript
```


## Objects
en palabras de la MDN: “Las clases de JavaScript, introducidas en ECMAScript 2015, son principalmente azúcar sintáctica sobre la herencia existente basada en prototipos de JavaScript. La sintaxis de clase no introduce un nuevo modelo de herencia orientado a objetos a JavaScript.”

[Classes MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
```Javascript
var miAuto = {
marca: "Toyota",
modelo: "Corolla",
ano: 2020
}
//Acceder a una propiedad del objeto:
miAuto.marca 
// "Toyota"
//Se pueden agregar propiedades que van a ser una función, se les llama métodos de objetos.
var miAuto = {
marca: "Toyota",
modelo: "Corolla",
año: 2020, 
detallesDelAuto: function () {
	console.log(`Auto ${this.modelo}${this.año}`);
}

// miAuto.detallesDelAuto();
//Auto Corolla 2020
```

### Función constructora
 Template para crear objetos
```Javascript
var brands = ['Toyota', 'Mazda', 'Renault']

 function Car(brand, model, year) {
    this.brand = brand
    this.model = model
    this.year = year
}
var c = new Car(brands[1], `serie1`, 2000);
```