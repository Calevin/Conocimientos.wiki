## Globals
Los modulos globales son módulos del core.

[Node.js Documentation](https://nodejs.org/api/globals.html)

### Variables globales
```javascript
// Seteando variables globales
 global.test = 'Ejemplo';
 console.log(test);
 console.log(global.test);
```

### File system
```javascript
const fs = require('fs');

function leer(ruta, cb) {
    fs.readFile(ruta, (err, data) => {
        if(err){
            console.error('No he podido escribirlo', err);
        } else {
            cb(data.toString());
        }
    });
}

function escribir(ruta, contenido, cb) {
    fs.writeFile(ruta, contenido, function (err) {
        if (err) {
            console.error('No he podido escribirlo', err);
        } else {
            console.log('Se ha escrito correctamente');
        }

    });
}

function borrar(ruta, cb) {
    fs.unlink(ruta, cb);
}
```

### Console
```javascript
// Console
 console.log('LOG')
 console.info('INFO')
 console.warn('WARN')
 console.error('ERROR')

// console.table()
 console.table([
     { a: 1, b: 'Y' }
    , { a: 'Z', b: 2 }
]);
// ┌─────────┬─────┬─────┐
// │ (index) │  a  │  b  │
// ├─────────┼─────┼─────┤
// │    0    │  1  │ 'Y' │
// │    1    │ 'Z' │  2  │
// └─────────┴─────┴─────┘

// console.group();
// EJEMPLO 1
 console.group('despedida');
 	console.log('adios');
 	console.group();
 		console.log('Carlos');
 	console.groupEnd();
 console.groupEnd();

// despedida
// adios
//   Carlos 

// Count
 console.count('veces');
 console.count('veces');
 console.count('veces');
 console.countReset('veces');
 console.count('veces');
// veces: 1
// veces: 2
// veces: 3
// veces: 1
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

### HTTP
 Node nos ofrece el modulo HTTP el cual nos permite principalmente crear un servidor en nuestro computador.
En este modulo encontraremos todo lo necesario que necesitamos para crear un sistema de rutas, que responderá cada ruta, los header que podrá mandar, etc.
Uno de los métodos principales de este modulo es createServer, el cual nos permitirá abrir un puerto para crear el servidor.

```javascript
const http = require('http');

http.createServer(router).listen(3000);

function router(req, res) {
    console.info('Nueva Petición');
    console.log(req.url);
    res.writeHead(200, {'Content-Type': 'text/plain'});
    //escribir respuesta al usuario
    //res.write('esto es un mensaje para ver que hace en http');
    res.write('Ruta => '+ req.url);
    switch (req.url) {
        case '/hola':
            res.write('\n\rHola desde la ruta'+ req.url);
            res.end();
            break;
        default:
            res.write('\n\rError 404');
            res.end();

    }
}
console.info('escuchando 3000');
```

## OS
El modulo de Node para OS me permite acceder a elementos de muy bajo nivel, y es útil en diferentes contextos.

```javascript
const os = require('os');

// Ver plataforma
console.log(os.platform()); 

// el hostname de la máquina
console.log(os.hostname()); 

// Acceder a mi interfaz de red activas en mi máquina, puedo saber  IPVX
console.log(os.networkInterfaces());

// Muestra los directorios temporales, temproales una imagen que voy a procesar
console.log(os.tmpdir()) 

// Me permite saber cual es el directorio raíz
console.log(os.homedir())

// Ver arquitecura del OS 
console.log(os.arch());  

// información de las cpus de mi pc.
console.log(os.cpus()); 

// Muestran todos los errores de sistema.
console.log(os.constants); 

// Acceder a espacios de memoria es muy útil para saber si hay memoria suficiente.
// Ver bytes libres
console.log(os.freemem()); 
// console.log(kb(os.freemem()));
// console.log(mb(os.freemem()));
// console.log(gb(os.freemem()));

// Me muestra la memoria disponible del pc.
console.log(gb(os.totalmem())); 

const SIZE = 1024;
function kb(bytes) { return bytes / SIZE }
function mb(bytes) { return kb(bytes) / SIZE }
function gb(bytes) { return mb(bytes) / SIZE }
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

## Require e Import
 Exports, archivo modulo.js
```javascript
function saludar() {
    console.log('Hola mundo!!');
}

module.exports = {
    saludar,
    propiedad: 'Hola que tal'
};

```
 Require
```javascript
// Traer modulo
const { saludar, propiedad } = require('./mi-modulo');
// Ejecutar una función del modulo
saludar();
console.log(propiedad );
```

### Version ES6
 Exports, archivo modulo.mjs
```javascript
function saludar() {
    console.log('Hola mundo!!');
}

export default {
    saludar,
    prop1: "Soy un modulo experimental",
};
```
 Import
```javascript
import modulo from './modulo.mjs'

console.log(modulo.prop1);
modulo.saludar();
```

## Ejemplo Modulo: bcrypt 

La función de cifrado de bcrypt nos permite construir una plataforma de seguridad utilizando contraseñas encriptadas con Salt.

```javascript
const bcrypt = require('bcrypt');

const password = '1234Segura!';

bcrypt.hash(password, 5, function(err, hash) {
    console.log(hash); 

    bcrypt.compare('password', hash, function(err, res) {
        // console.log(err)
        console.log(res)
    })
});
```

## Ejemplo Modulo: Moment. js
 Es una librería que nos permite solventar estos problemas e implementa un sistema de manejo de fechas mucho más cómodo.
```javascript
const moment = require('moment')
const ahora = moment();

// Para formatear una fecha
ahora.format('MM/DD/YYYY HH:MM A'); // 04/11/2020 20:10 PM

// Para validad una fecha
// Nos dara **true** o **false** dependiendo de si la fecha es valida o no
moment('2020-04-11').isValid(); 

// Para encontrar cuanto tiempo ha pasado hasta hoy
moment('2018-04-11').fromNow(); // Hace 2 años

// Para agregar o eliminar años, días o meses
moment('2020-04-11').add(1, 'years'); // 2021-04-11
moment('2020-04-11').subtract(1, 'years'); // 2019-04-11
```

## Ejemplo Modulo: Sharp 
Sharp puede convertir imágenes grandes en imágenes JPEG, PNG más pequeñas y compatibles con la web de diferentes dimensiones.
```javascript
const sharp = require('sharp')

// La siguiente reducira una imagen de 120x120 o cualquier tamaño a 80x80 
// y lo guardara en una imagen mas pequeña sin eliminr la original.
sharp('imagen.png').resize(80, 80).toFile('imagen_80x80.png');
```
## Datos en memoria
### Buffers
Un buffer es un espacio de memoria (en la memoria ram), en el que se almacenan datos de manera temporal.

Es la forma mas cruda en la que se pueden almacenar los datos. (Se guardan en bytes y no se especifica el tipo de dato)

En la consola, los datos se muestran en formato hexadecimal.

Para crear un buffer, con 4 espacios por ejemplo, podemos hacerlo con la siguiente sintaxis.
```javascript
// Creacion de un bufer básico</h3>
let buffer = Buffer.alloc(4);
console.log(buffer); 
// Output:
// <Buffer 00 00 00 00>
```
Otras formas de crear un buffer</h3>
```javascript
// Datos en un arreglo
let buffer2 = Buffer.from([1,2,3]);
console.log(buffer2);
```
Datos de tipo string
```javascript
let buffer3 = Buffer.from('Hola');
console.log(buffer3);
console.log(buffer3.toString());
```
Guardar el abecedario en un buffer
```javascript
let abc =  Buffer.alloc(26);
console.log(abc);

for (let i = 0; i< abc.length; i++){
  abc[i] = i + 97;
}

console.log(abc);
console.log(abc.toString())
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