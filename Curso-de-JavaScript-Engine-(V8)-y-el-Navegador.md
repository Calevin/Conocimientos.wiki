### Cronologia

* (1995) Mocha
* (1995) LiveScript
* (1995) JavaScript
* (1995) JScript (Microsoft)
* (1997) ECMA
* (2008) V8
* (2009) Node.js
* (2010) Framework
* (2016) ES6

### ECMAScript
 Es una especificación estandarizada por Ecma International. Fue creado para estandarizar JavaScript y para ayudar a fomentar múltiples implementaciones independientes. 

### JavaScript Engine
 Es el motor de JS (corre en el navegador) su función es **interpretar** el código JavaScript y **compilarlo** a Machine Code para que la máquina pueda entenderlo.

 El proceso se hace mediante **Just in time compiler**: compilación en tiempo real.

### V8, el JavaScript Engine de Chrome
V8 es un motor open-source escrito en C++ para compilar JavaScript y WebAssembly en código máquina. Esto quiere decir que traduce JavasScript a un código puramente digital capaz de ser interpretado por la CPU donde se ejecuta.

Este motor fue desarrollado por Google para Google Chrome y su primera versión vio la luz en 2008 junto con la primera versión del navegador.

 Es usado por: 
* Chrome (y otros navegadores basados en Chromiun como Brave, Opera, Vivaldi and Microsoft Edge) 
* Node.js runtime environment
* V8.NET
* Electron desktop application framework

### Paso a paso

* Una vez el motor recibe un archivo JS genera un Global enviroment
* En el Global enviroment se genera un Global object llamado **window**. (window viene con APIs del navegador)
* También se genera una variable **this**, **this** depende del contexto, en el entorno global **this** es igual al objeto global (a window)
* Después de generado el entorno global, comienza a correr nuestro código en el contexto de ejecución, a través de un stack de tareas
* Una vez que el motor comienza a interactuar con el navegador, genera un parseo del documento completo, para encontrar las keywords y las pasa al AST (abstract syntax tree). Ver: [AST Explorer](https://astexplorer.net/)
* Una vez se tiene el AST, el motor lo pasa al interpreter para retornar bytecode
* Si en la interpretación del AST ve mucho código que se repite y que se puede optimizar entra el profiler (Monitor), optimiza el código y lo regresa compilado como bytecode. **En este paso se da el hoisting**

### Hoisting

* Si llamamos una variable antes de ser declarada, el compiler crea la variable en la memory heap y la inicializa como undefined
* En el caso de las funciones es distinto, primero mandamos a llamar a las funciones antes de ejecutarlas.
* El hoisting a veces funciona pero no tenemos control de las variables que se van a cambiar
* Si llamamos a una constante (const) antes de inicializar retorna un error de tipo: Uncaught ReferenceError, que corresponde a variables que son referenciadas pero no pudieron ser capturadas

### Memory Heap
 Donde se van a almacenar los valores de las variables y las funciones.

### Call Stack
_Los valores primitivos son almacenados en algo llamado Call Stack_

* Call Stack define Como se mandan a llamar las variables y las funciones
* Las tareas en el callstack se apilan de abajo hacia arriba.
* Se llaman de la última que mandamos a llamar hacia abajo
* En la base de la pila reposa el Global Object
* Si una función llama a otra, la pone encima de la pila.
* Se ejecuta una tarea a la vez (sincronía)
* Una vez que se van ejecutando las tareas se van retirando de la pila
* Al ejecutar todas las tareas se retira el Global object.

_Se puede ver en las Chrome Dev Tools_

[Video de Sasha](https://www.youtube.com/watch?v=ygA5U7Wgsg8&feature=youtu.be)

### Garbage Collection
El algoritmo **Mark & Sweep** hace referencia a cuando un tipo de dato se vuelve inalcanzable para el programa.

Se toma una raíz la cual es el Objeto Global y a medida que el programa avanza, los objetos van creando o borrando referencias a sus raíces.

Cuando un objeto se queda con 0 referencias, se dice que el objeto es inalcanzable y es aquí cuando el Garbage Collector entra a hacer su trabajo (Liberar el espacio que usaban esas variables u objetos)

Desde 2012 los navegadores usan un Garbage Collector basado en este algoritmo, que ha ido recibiendo mejoras en su implementación constantemente.

Ver más información acerca del algoritmo Mark & Sweep y de cómo hace JavaScript para gestionar su memoria en éste [enlace](https://developer.mozilla.org/es/docs/Web/JavaScript/Gestion_de_Memoria)

### Links
[Evolución de la web](http://www.evolutionoftheweb.com/?hl=es)
[JavaScript Visualized](https://dev.to/lydiahallie/javascript-visualized-the-javascript-engine-4cdf)

