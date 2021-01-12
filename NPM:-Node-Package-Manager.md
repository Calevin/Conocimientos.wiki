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

## Link
https://nodejs.org/es/

https://www.npmjs.com/
