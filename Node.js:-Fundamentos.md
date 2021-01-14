## Que es?
 Node.js es un entorno de ejecución de JavaScript fuera del navegador. Se crea en 2009, orientado a servidores.

 Características:

* Concurrencia: Es monohilo, con todas sus entradas y salidas asíncronas (no queda bloqueado).

* Motor V8: Creado por Google en 2008 para Chrome. Escrito en C++. Convierte JS en código máquina en lugar de interpretarlo en tiempo real.

* Todo funciona en base a Módulos, que son piezas de código muy pequeñas que modularizan nuestros sistemas y ayudan a entender mejor el código.

* Orientación a Eventos, existe un bucle de eventos que se ejecuta constantemente. Lo que nos permite programar de forma reactiva, lo que quiere decir que podemos programar con la lógica de “Cuando sucede algo, se ejecuta esta parte de mi código y eso a su vez dispara otra parte”.

## EventLoop: asíncrona por diseño
* Event Queue: Contiene todos los eventos que se generan por nuestro código (Funciones, peticiones, etc.), estos eventos quedan en una cola que van pasando uno a uno al Event Loop.

* Event Loop: Se encarga de resolver los eventos ultra rápidos que llegan desde el Event Queue. En caso de no poder resolverse rápido, enviá el evento al Thread Pool.

* Thread Pool: Se encarga de gestionar los eventos de forma asíncrona. Una vez terminado lo devuelve al Event Loop. El Event Loop vera si lo pasa a Event Queue o no. **Esta es la diferencia claves de otros lenguajes del lado del servidor, como PHP, Java, etc, que por defecto son sincronos**. Thread Pool levanta un hilo nuevo para cada proceso/evento .

## Monohilo: implicaciones en diseño y seguridad
 Que pasa al ejecutar un 
```javascript
console.log('Hola mundo');
```

1. Va a abrirse un proceso, ese proceso es un proceso de node
2. Interpreta todo el archivo
3. Lo Convierte a código maquina
4. Prepara todo lo que necesita para ejecutarse
5. Se ejecuta
6. Se cierra el proceso

### Desventajas del monohilo
* Si no se manejan bien los errores y uno rompe, ya no continua con los procesos posteriores
* Hay que estar pendiente de todo el código

## Variables de entorno
 Ejemplo ejecución 
```
NOMBRE=Sebas APELLIDO=Barreto node conceptos/entorno.js
```
 Codigo
```javascript
let nombre = process.env.NOMBRE || 'Sin nombre';
let web = process.env.APELLIDO|| 'Sin apellido';

console.log('Hola '+ nombre);
console.log('Mi web es '+ web);
```

## Utilidades
[Demonio para re-compilar código en caliente: nodemon](https://nodemon.io/)
```
nodemon codigo.js
```

### PM2
[Similar a nodemon pero para prod: PM2](https://pm2.keymetrics.io/)
```
// Instalacion
npm install pm2 -g

// Levantar app
pm2 start

// Para ver que tenemos corriendo
pm2 status

// Ver logs
pm2 log

// Stopear (puede recibir el ID del proceso o el nombre del archivo)
pm2 stop
```

## Errores (try / catch)
 Cuando se genera un error, node propaga el error hacia arriba, hasta que esta es caputado. si el error no se captura node se detiene.
```javascript
const badfunction = () => 5 + z;
try {
    badfunction()
} catch (error) {
    console.log('bad function ha fallado')
    console.error(error.message)
}
console.log('continuamos...')
```
 Asíncrono
```javascript
function serompeASYNC(callback) {

    setTimeout(function () {
        try {
            return z+3;
        } catch (error) {
            console.log('error funcion asincrona');

            // "RETORNO"
            callback(error);
        }
    },1000);
}

serompeASYNC( function (error) {
   console.log('Manejo Error', error.message);
} );
```

### Procesos hijo
 En node podemos crear procesos hijos (Child Process) que ejecuten cualquier acción de nuestro sistema operativo, como si nos encontráramos en la linea de comandos.

Podemos llamar a exec para ejecuciones sencillas:
```javascript
const { exec } = require('child_process')

exec('ls -la', (err, stdout) => {
    (err) ?
    console.log(err) :
    console.log(stdout)
})
```

Podemos llamar a spawn para obtener el proceso: La ventaja de este enfoque es que obtienes mayor control del proceso, y del estado en el que se encuentra
```javascript
const { spawn } = require('child_process')
const myprocess = spawn('ls')

process.stdout.on("data", data => console.log(data.toString()));
process.on("exit", () => console.log("process end"));
```


## Process
[Documentacion Process events](https://nodejs.org/dist/latest-v12.x/docs/api/process.html)

El objecto process es una instancia de EventEmitter; podemos suscribirnos a el para escuchar eventos de node.

### UncaughtException
 Permite capturar cualquier error que no fue caputurado previamente. Esto evita que Node cierre todos los hijos al encontrar un error no manejado.
```javascript
process.on('uncaughtException', (error, origen) => console.log(error, origen));
```

### unhandleRejection
 Como el anterior pero para promesas que no se catcheados

### exit
 Se ejecuta cuando node detiene el eventloop y cierra su proceso principal.
```javascript
process.on('exit', () => console.log('Adios'));
```

### beforeExit
```javascript
process.on('beforeExit', () => console.log('El proceso va a terminar'));
```

### Args
Algo muy interesante que también se puede hacer con process es tomar argumentos que le pases al ejecutar el programa. Por ejemplo si ejecutás:
```
node process.js "Sebastian Ezequiel" Barreto 33
```

Al invocar en mi código a process.argv, este almacenará un array cuyo dos primeros valores siempre serán:

1. La ruta absoluta donde está instalado Node en tu sistema.
2. La ruta absoluta del archivo que estamos ejecutando con Node.
3. Y el resto de los índices se irán ocupando con los valores que le pasamos en orden. En el ejemplo que di serían:

* “Sebastian Ezequiel”
* “Barreto ”
* “33”
```javascript
const [, , nombres, apellido, edad] = process.argv;

console.log(nombres);   //Imprimirá "Sebastian Ezequiel”"
console.log(apellido);  //Imprimirá "Barreto "
console.log(edad);      //Imprimirá "33"
```

### Streams
Las Streams son colecciones de datos, como matrices o cadenas. La diferencia es que las transmisiones pueden no estar disponibles de una vez y no tienen que caber en la memoria. Esto hace que las transmisiones sean realmente poderosas cuando se trabaja con grandes cantidades de datos, o datos que provienen de una fuente externa o un fragmento a la vez.

Los streams son puntos de lectura de Buffers, con estos podemos declarar que acciones ejecutar cuando se recibe un buffer. Existen tres tipos de streams, stream de lectura, de escritura y de lectura y escritura.
```javascript
const fs = require('fs');
const server = require('http').createServer();

server.on('request', (req, res) => {
  const src = fs.createReadStream('./big.file');
  src.pipe(res);
});

server.listen(8000);
```
Cuando un cliente solicita ese archivo grande, lo transmitimos un fragmento a la vez, lo que significa que no lo almacenamos en la memoria intermedia.

[Understanding Streams in Node.js](https://nodesource.com/blog/understanding-streams-in-nodejs)

[Qué son los Streams en NodeJS, cómo podemos usar streams para comunicar un flujo de información de un lugar a otro.](https://desarrolloweb.com/articulos/streams-nodejs.html)

## Debugger
 Ejecutar
```
node --inspect modulos/mi-http.js
```
 Abrir en chrome una pestaña con```chrome://inspect ```, abajo en Target aparece para seleccionar el modulo, hacer click en "inspect"

 También se puede abrir una carpeta con Sources -> "Add folder to workspace" y encontrar el archivo que se esta inspeccionando.