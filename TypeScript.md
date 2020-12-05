# TypeScript 

## Configuracion de la compilacion
Se hace mediante el archivo: [tsconfig.json](https://www.staging-typescript.org/tsconfig)
```json
{
  "compilerOptions": {
    "outDir": "./dist"
  },

  "include": [
    "src/**/*.ts"
  ],
  "exclude": [
    "src/**/*-test.ts"
  ]
}
```
## Comandos
```
// crear un tsconfig.json
tsc --init
```
```
// inicia un proceso que esta compilando todo el tiempo
tsc --watch
```
## Variables
```js
//tipo implicito
let isConectado = true;
//tipo explicito (no es necesario el valor al declarar)
let isInscripto: boolean;

isInscripto  = true;
```