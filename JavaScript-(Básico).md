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
### Funciones Declarativas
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
### Funciones De Expresión (anonimas)
Las funciones de expresión son aquellas que guardamos en una variable, por lo tanto, no es necesario nombrarlas y tienen la siguiente sintaxis:
```
var <Nombre de la variable> = function(<Parametros>){<Instrucciones>}
```
EJEMPLO:
```Javascript
var suma = function(a, b){ return a+b; }
```

_Los template strings nos permiten asignar valores dentro de un string. Ejemplo:_
```Javascript
`Hola ${variable}`
```