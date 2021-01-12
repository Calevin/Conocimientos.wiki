## Comandos

```npm init```:  Crea el package.json

## Paquetes
### Instalar paquete
```npm install```: Sin argumento instala todo lo que esta seteado en el package.json

```npm install <pkg>```: Con argumento instala el paquete indicado

```–save``` : Este documento que vas a instalar dentro del proyecto es necesario para vivir en producción. Hay que tener cuidado con los paquetes que instalamos, cuando es a producción y cuando no lo es.

```–save-dev```: Este documento que vamos a instalar solo es necesario en nuestro entorno local o en el de desarrollo. Es importante no mandar dependencias a producción ni omitir algunas que deban de estar en producción.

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

## Link
https://nodejs.org/es/

https://www.npmjs.com/
