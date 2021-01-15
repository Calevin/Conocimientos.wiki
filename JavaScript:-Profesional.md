## DOM 
El **DOM** es la representación que hace el navegador de un documento HTML.

El navegador interpreta el archivo HTML y cuando termina de transformarlo al DOM se dispara el evento **DOMContentLoaded** lo que significa que todo el documento está disponible para ser manipulado.

## <script>
Los scripts puede ser externos o embebidos. Todo script que carguemos en nuestra página tiene un llamado y una ejecución.

Hay que tener en cuenta que cuando carga una página y se encuentra un script a ejecutar toda la carga se detiene. Por eso se recomienda agregar tus scripts justo antes de cerrar el body para que todo el documento esté disponible

Tanto con async como defer podemos hacer llamados asíncronos pero tiene sus diferencias:

* async: Con async podemos hacer la petición de forma asíncrona y no vamos a detener la carga del DOM hasta que se haga la ejecución del código.
* defer: La petición es igual asíncrona como en el async pero va a deferir la ejecución del Javascript hasta el final de que se cargue todo el documento.

## Scope
El Scope o ámbito es lo que define el tiempo de vida de una variable, en que partes de nuestro código pueden ser usadas.
```javascript
       function printNumbers() {
         var i;
         for (i = 0; i < 10; i++) {
           function eventuallyPrintNumber(n) {
             setTimeout(function() {
               console.log('eventually: ', n);
             }, 100);
           }
           let n = i;
           console.log('i: ', i);
           eventuallyPrintNumber(n);
         }
       }

       printNumbers();
```
### Global Scope
Variables disponibles de forma global se usa la palabra var, son accesibles por todos los scripts que se cargan en la página. Aquí hay mucho riesgo de sobreescritura.

### Function Scope
Variables declaradas dentro de una función sólo visibles dentro de ella misma (incluyendo los argumentos que se pasan a la función).

### Block Scope
Variables definidas dentro de un bloque, por ejemplo variables declaradas dentro un loop while o for. Se usa let y const para declarar este tipo de variables.

### Module Scope
Cuando se denota un script de tipo module con el atributo type="module las variables son limitadas al archivo en el que están declaradas.

## Closures
Son funciones que regresan una función o un objeto con funciones que mantienen las variables que fueron declaradas fuera de su scope.

Los closures nos sirven para tener algo parecido a variables privadas, característica que no tiene JavaScript por default. Es decir encapsulan variables que no pueden ser modificadas directamente por otros objetos, sólo por funciones pertenecientes al mismo.

 Esto se logra con IIFE(Immediately-invoked function expressions), es una función que se llama de la siguiente manera: (function(){})().
```javascript
(function() {
    let color = "green";

    function printColor() {
        console.log(color);
    }

    printColor();
})();
```
Al hacer esto ya la variable color no estará en un ámbito global sino funcional. Cuando combinamos un scope con una función sucede esto que ya hicimos, el famoso clousure. La función que se encuentra en su interior puede acceder a la variable.

## this 
this se refiere a un objeto, ese objeto es el que actualmente está ejecutando un pedazo de código.

No se puede asignar un valor a this directamente y este depende de en que scope nos encontramos:

* Cuando llamamos a this en el **Global Scope o Function Scope**, se hace referencia al objeto window. A excepción de cuando estamos en strict mode que nos regresará undefined.
* Cuando llamamos a this desde una función que está contenida en un objeto, this se hace referencia a ese objeto.
* Cuando llamamos a this desde una “clase”, se hace referencia a la instancia generada por el constructor.

## Los métodos call, apply y bind
Estas funciones nos sirven para establecer el valor de this, es decir cambiar el contexto que se va usar cuando la función sea llamada.

Las funciones call, apply y bind son parte del prototipo Function. Toda función usa este prototipo y por lo tanto tiene estas tres funciones.

* functionName.call(): Ejecuta la función recibiendo como primer argumento el this y los siguientes son los argumentos que recibe la función que llamó a call.
* functionName.apply(): Ejecuta la función recibiendo como primer argumento el this y como segundo un arreglo con los argumentos que recibe la función que llamó a apply.
* functionName.bind(): Recibe como primer y único argumento el this. No ejecuta la función, sólo regresa otra función con el nuevo this integrado.

## Prototype
En Javascript todo son objetos, no tenemos clases, no tenemos ese plano para crear objetos.

Todos los objetos “heredan” de un prototipo que a su vez hereda de otro prototipo y así sucesivamente creando lo que se llama la prototype chain.

La keyword new crea un nuevo objeto que “hereda” todas las propiedades del prototype de otro objeto. No confundir prototype con proto que es sólo una propiedad en cada instancía que apunta al prototipo del que hereda.

### Herencia Prototipal
Por default los objetos en JavaScript tienen cómo prototipo a Object que es el punto de partida de todos los objetos, es el prototipo padre. Object es la raíz de todo, por lo tanto tiene un prototipo padre undefined.

Cuando se llama a una función o variable que no se encuentra en el mismo objeto que la llamó, se busca en toda la prototype chain hasta encontrarla o regresar undefined.

La función hasOwnProperty sirve para verificar si una propiedad es parte del objeto o si viene heredada desde su prototype chain.

## Parsers y el Abstract Syntax Tree
El JS Engine recibe el código fuente y lo procesa de la siguiente manera:

* El parser descompone y crea tokens que integran el AST.
* Se compila a bytecode y se ejecuta.
* Lo que se pueda se optimiza a machine code y se reemplaza el código base.
* Un SyntaxError es lanzado cuando el motor JavaScript encuentra partes que no forman parte de la sintaxis del lenguaje y esto lo logra gracias a que se tiene un AST generado por el parser.

### Parsing
El parser es del 15% al 20% del proceso de ejecución por lo que hay que usar parser del código justo en el momento que lo necesitamos y no antes de saber si se va a usar o no.

La mayoría del código JS no se ejecuta, por esto tenemos que empaquetar nuestro código de forma eficiente, a esto se le llama bunding y code splitting, separaremos el código y lo cargaremos cuando sea necesario solamente (esto se ve mucho en la SPA).

Existen distintas forma de parsear, concretamente dos, veamos cómo lo hace el V8.

* Eager Parsing: En este caso se van a encontrar todos los errores de sintaxis y se crear el AST (árbol que representa el programa), también se construye los scopes.

* Lazy Parsing: En este caso se retrasa el análisis de alguna parte del código porque no es necesaria todavía, logrando un x2 de rápido en la lectura, **no** se crea el AST y los scopes se construyen parcialmente.

## Token
 Codigo original
```
> var answer = 6 * 7;
```
 Tokenizado:
```
< [
	    {
	        "type": "Keyword",
	        "value": "var"
	    },
	    {
	        "type": "Identifier",
	        "value": "answer"
	    },
	    {
	        "type": "Punctuator",
	        "value": "="
	    },
	    {
	        "type": "Numeric",
	        "value": "6"
	    },
	    {
	        "type": "Punctuator",
	        "value": "*"
	    },
	    {
	        "type": "Numeric",
	        "value": "7"
	    },
	    {
	        "type": "Punctuator",
	        "value": ";"
	    }
	]
```
## Que es Abstract Syntax Tree (AST)
 Es una estructura de datos ampliamente usada por compiladores, debido a su propiedad de representar la estructura del codigo del programa. 
En otras palabras es el resultado del analisis de la sintaxis de un compilador

[Ejemplo](https://astexplorer.net/#/gist/4ced61592ead530d5f91a3a361556675/c4efced70031074bf5b21f216c85a6a3dc6946a5)

## Cómo funciona el JavaScript Engine

[JavaScript Visualized: the JavaScript Engine](https://dev.to/lydiahallie/javascript-visualized-the-javascript-engine-4cdf)

Cada navegador tiene su implementación de JavaScript Engine:

* Chrome: V8
* Firefox: SpiderMonkey
* Edge: Chackra
* Safari: JavaScriptCore 

Una vez tenemos el AST ahora hay que convertirlo a Bytecode.

### Bytecode 
 Es como el código assembler pero en lugar de operar en el procesador opera en la máquina virtual V8 del navegador.

### Machine code 
 Es el más bajo nivel, es código binario que va directo al procesador.

### El profiler 
 Se sitúa en medio del bytecode y el optimizador. El profiling toma anotaciones de bytecode y si muchas repeticiones en el código puede hacer optimizaciones. Cuando una función está hot significa que es hora de optimizar esa parte del código, eso sucede, por ejemplo, cuando se llama muchas veces. Allí es donde se pasa a machine code. Cuando una función cambia se quita la optimización y se pasa a bytecode.

### Hot Functions
Cada máquina virtual tiene sus particularidades, por ejemplo V8 tiene algo llamado Hot Functions.

Cuando una sentencia función es ejecutada muy frecuentemente, V8 la denomina como una hot function y hace una optimización que consiste en convertirla a machine code para no tener que interpretarla de nuevo y agilizar su ejecución.

## Event Loop
El Event Loop hace que Javascript parezca ser multihilo a pesar de que corre en un solo proceso.

El Event Loop es un loop que está ejecutando todo el tiempo y pasa periódicamente revisando las queues y el stack moviendo tareas entre estas dos estructuras.

Javascript se organiza usando las siguientes estructuras de datos:

* Stack:
 Va apilando de forma organizada las diferentes instrucciones que se llaman. Lleva así un rastro de dónde está el programa, en que punto de ejecución nos encontramos.

* Memory Heap:
 De forma desorganizada se guarda información de las variables y del scope.

* Schedule Tasks:
 Aquí se agregan a la cola, las tareas programadas para su ejecución. (Ejemplo un timeout). De acá pasan al Task Queue
* Task Queue:
 Aquí se agregan las tares que ya están listas para pasar al stack y ser ejecutadas. El stack debe estar vacío para que esto suceda.
* MicroTask Queue:
 Aquí se agregan las promesas. Esta Queue es la que tiene mayor prioridad.

## Promesas

Para crear las promesas usamos la clase Promise. 

El constructor de Promise recibe un sólo argumento, un callback con dos parámetros, resolve y reject. resolve es la función a ejecutar cuando se resuelve y reject cuando se rechaza.

**El async/await es sólo syntax sugar de una promesa, por debajo es exactamente lo mismo.**

La clase Promise tiene algunos métodos estáticos bastante útiles:

* Promise.all: Da error si una de las promesas es rechazada.
* Promise.race: Regresa sólo la promesa que se resuelva primero.

Las Promesas tienen 3 estados posibles:

* pendiente (pending): estado inicial, no cumplida o rechazada.
* cumplida (fulfilled): significa que la operación se completó satisfactoriamente.
* rechazada (rejected): significa que la operación falló.

## Getters y setters
Los getters y setters son funciones que podemos usar en un objeto para tener propiedades virtuales. Se usan los keywords set y get para crear estas propiedades.

Estas propiedades al ser funciones pueden llevar una validación de por medio y ser usadas con el operador de asignación como si fueran una variable más dentro del objeto.
```javascript
var person = {
  firstName: "John",
  lastName : "Doe",
  language : "",
  get lang() {
    return this.language.toUpperCase();
  },
  set lang(value) {
    this.language = value.toUpperCase();
  }
};
//
person.lang = "en";
//
console.log(person.lang);//EN
```

## Proxy
El proxy sirve para interceptar la lectura de propiedades de un objeto (los get, y set) entre muchas otras funciones. Así, antes de que la llamada llegue al objeto podemos manipularla con una lógica que nosotros definamos.
```javascript
var handler = {
    get: function(target, name){
        return name in target?
            target[name] :
            37;
    }
};

var p = new Proxy({}, handler);
p.a = 1;
p.b = undefined;

console.log(p.a, p.b); // 1, undefined
console.log('c' in p, p.c); // false, 37
```

## Generators
Los generadores son funciones especiales, pueden pausar su ejecución y luego volver al punto donde se quedaron recordando su scope.

Algunas de sus características:

* Los generadores regresan una función.
* Empiezan suspendidos y se tiene que llamar next para que ejecuten.
* Regresan un value y un boolean done que define si ya terminaron.
* yield es la instrucción que regresa un valor cada vez que llamamos a next y detiene la ejecución del generador.
```javascript
function* idMaker() {
    var index = 0;

    while(true) {
        yield index++;
    }
}

var gen = idMaker(); // "Generator { }"

console.log(gen.next().value); // 0
console.log(gen.next().value); // 1
console.log(gen.next().value); // 2

```
Métodos:
* next(): Retorna el valor ofecido por la expresión yield

* return(): Retorna el valor dado y finaliza el generador.

* throw(): Lanzá un error al generador


Tambien el yield podemos usarlo para delegar el siguiente next() a otro generador usando yield*, ejemplo:
```javascript
function* generator(){
	yield 1
	yield* anotherGenerator() //delega a la funcion anotherGenerator()
	yield 2
}

function* anotherGenerator(){
	yield 5
	yield 10
	yield 15
}

const gen = generator()

gen.next().value // 1
gen.next().value // 5
gen.next().value // 10
gen.next().value // 15
gen.next().value // 2
```

## Fetch - Cómo cancelar peticiones
La peticiones AJAX permitieron en su tiempo hacer peticiones asíncronas al servidor sin tener que detener la carga de la página. Hoy en día se utiliza la función fetch para esto.

Con fetch tenemos algo llamado AbortController que nos permite enviar una señal a una petición en plena ejecución para detenerla.
```javascript
loadButton.onclick = async function() {
 
  // Declaramos la variable antes para después tener acceso a ella
  // en el botón de cancelar petición fetch
  controller = new AbortController();
  try {
    const response = await fetch(url, { signal: controller.signal });
// ...
  }
}
...
stopButton.onclick = function() {
// Si deseamos detener tenemos que llamar al abort controller.container
// El abort envía una señal al fetch y hace que la petición se cancele
  controller.abort();
};
```

## Service Workers
Sirven para hacer que nuestras aplicaciones funcionen Offline.

Muy usados en las Progressive Web Apps (PWA) los Service Workers son una capa que vive entre el navegador y el Internet.

Parecido a como lo hacen los proxys van a interceptar peticiones para guardar el resultado en cache y la próxima vez que se haga la petición tomar del cache ese resultado.

Están destinados, entre otras cosas, a permitir la creación de experiencias offline efectivas, interceptando peticiones de red y realizando la acción apropiada si la conexión de red está disponible y hay disponibles contenidos actualizados en el servidor. También permitirán el acceso a notificaciones tipo push y APIs de sincronización en segundo plano.

Un service worker observará el siguiente ciclo de vida:

* Descarga
* Instalación
* Activación

El service worker se descarga inmediatamente cuando un usuario accede por primera vez a un sitio controlado por el mismo.

Después de esto se descarga cada 24 horas aproximadamente. Se puede descargar con más frecuencia, pero debe ser descargado cada 24 horas para prevenir que una mala programación sea molesta durante mucho tiempo.