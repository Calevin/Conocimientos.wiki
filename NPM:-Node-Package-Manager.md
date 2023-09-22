En 2009, se crea [Nodejs](https://nodejs.org/es/), un entorno de ejecución de JavaScript en el lado del servidor. En este año también se crea NPM, el gestor de dependencias que nace junto a Nodejs.

La [página oficial de NPM](https://www.npmjs.com/) permite conocer toda la información de un paquete

### Verbose
```npm run <comando> --dd```: Correr comando en modo verbose

### Dry Run
```npm install --dry-run <paquete>```: Simular la instalación de una dependencia, este comando mostrará el resultado de instalación sin instalarlo en el proyecto

### Inicializacion

```npm init```:  Crea el package.json

## Paquetes
### Instalar paquete
```npm install```: Sin argumento instala todo lo que esta seteado en el package.json

```npm install <pkg>```: Con argumento instala el paquete indicado

```–save``` : Este documento que vas a instalar dentro del proyecto es necesario para vivir en producción. Hay que tener cuidado con los paquetes que instalamos, cuando es a producción y cuando no lo es.

```–save-dev```: Este documento que vamos a instalar solo es necesario en nuestro entorno local o en el de desarrollo. Es importante no mandar dependencias a producción ni omitir algunas que deban de estar en producción.

```npm list```: Ver qué dependencias locales están instaladas

```npm list -g```: Ver qué dependencias globales están instaladas

### NPX
 NPX (Node Package Execute) permite ejecutar un comando de NPM remotamente.
```npx create next app```

### Actualizar paquetes

```npm outdate```: Revisar que paquetes disponen de nuevas versiones

```npm outdate --dd```: Para ver un output más detallado

```npm update```: Actualizar los paquetes que no están en la ultima versión

```npm install json-server@latest```: Actualizar un paquete especifico


### Eliminar paquetes

```npm uninstall json-server```: Eliminar un paquete de node_modules y del archivo package.json

```npm uninstall webpack --no-save```: Desinstalar un paquete de todo node_modules pero no del archivo package.json

### Listar paquetes 
```npm list -g --depth 0```: Listar paquetes instalados de forma global

## package.json
 Ejemplo
```
"dependencies": {
    "json-server": ">0.15.1",
    "moment": ">=2.26.0",
    "date-fns": "<2.14.0",
     "react": "<=16.12.0"
}
```

```^```: Si mantenemos el caret dentro de la configuración de nuestro package estamos garantizando que cuando realicemos una actualización o tengamos un cambio que podamos realizar, vamos a hacer actualización de los cambios menores y de los parches o bug fixes.
Para quedarnos en una sola versión eliminamos el caret.

```~```: Establece que vamos a recibir actualizaciones o cambios solamente de los cambios que son parches o bug fixes.

```<```: Versión menor a la indicada.
```<=```: Versión menor o igual a la indicada.
```>```: Versión mayor a la indicada.
```>=```: Versión mayor o igual a la indicada.

## Auditoria
```npm audit```: Revisar las vulnerabilidades

```npm audit fix```: En caso de tener vulnerabilidades

```npm audit --json```: Para poder generar un documento json, donde está la información un poco más detallada

## Scripts
 Los scripts NPM: Son comandos que podemos establecer para poder ejecutar desde la consola. Estos nos van a dar una serie de salidas según sea el caso.
 Podemos crear la cantidad de scripts que necesitemos. Estos scripts van a poder correr de forma nativa dentro de nuestra terminal.
```
{
  "name": "MyApp",
  "version": "1.0.0",
  "description": "",
  "main": "app.js",
  "scripts": {
    "test": "mocha --recursive ./tests/",
    "test:watch": "npm run test -- -w",
    "start": "nodemon --inspect ./app.js",
    "build": "rm -rf ./dist/ && gulp build"
  }
}
```

### Comandos
```npm run```: Muestra los scripts incluidos en el package.json

## Soluciones de problemas
```npm cache clear --force```: limpiar el cache

```npm cache verify```: Para verificar que verdaderamente se borro podemos usar

## Rimraf paquete 
 Paquete que sirve para borrar carpeta node_modules de manera segura
```npm install -g rimraf```


## Link
https://nodejs.org/es/

https://www.npmjs.com/
