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

## Debugger
 Ejecutar
```
node --inspect modulos/mi-http.js
```
 Abrir en chrome una pestaña con```chrome://inspect ```, abajo en Target aparece para seleccionar el modulo, hacer click en "inspect"
