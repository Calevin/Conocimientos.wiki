## Comandos
```
// Crea el package.json
npm init 
```

### Instalar paquete
 Sin argumento instala todo lo que esta seteado en el package.json
```
npm install
```
 Con argumento instala el paquete indicado
```
npm install <pkg>
```

```–save``` : Este documento que vas a instalar dentro del proyecto es necesario para vivir en producción. Hay que tener cuidado con los paquetes que instalamos, cuando es a producción y cuando no lo es.

```–save-dev```: Este documento que vamos a instalar solo es necesario en nuestro entorno local o en el de desarrollo. Es importante no mandar dependencias a producción ni omitir algunas que deban de estar en producción.

 Listar paquetes instalados de forma global
```
npm list -g --depth 0
```

## Link
https://nodejs.org/es/

https://www.npmjs.com/
