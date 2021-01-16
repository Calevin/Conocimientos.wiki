# TypeScript 
TypeScript es un superset de JavaScript que añade tipos a nuestras variables ayudando así a la detección de errores de forma temprana y mejorando el autocompletado.

Los navegadores no entienden TypeScript así que lo vamos a transpilar a JavaScript usando Parcel.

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
//instalar el compilador
npm install -g typescript
```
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

## Tipos especiales
```js
//Tipo: Any
//se infiere como any
//any es similar al var de js
let desconocido;
desconocido = 'cadena';
desconocido = 1;

let otrodesconocido: any;
otrodesconocido= 'otra cadena';
otrodesconocido= 2;

//Tipo: Void
let vacio: void;
//solo se puede "asignar" void

//Tipo: Never
//Significa que la funcion no va retornar algo valido
function retornaError(error: string): never{
   throw new Error('Error personal: ' + error);
}


//Tipo: Null y Undefined
let variableNoDefinida: undefined = undefined;
let variableNull = null;//infiere el tipo como any
let variableNullexplicito: null = null;

//Opcionales
fuction saludo(nombre?: string): string{
 if(nombre){
  return 'Hola ' + nombre
 }

 return 'Hola ';
}

console.log(saludo('Sebastian'));
console.log(saludo());
```
###  Creando alias para tipos de datos
```js
let paisId : string | number;
paisId = 'Arg';
paisId = 3;

let cadenaPaisesId : (string | number)[] =  ['Arg', 'Bra', 4];

```
### Creando tipo propio
```js
type Curso = string | number;
```
### Aserciones de tipo
```js
let codigoCurso: any;
codigoCurso = 100;
//Casting
let numeroCurso: number = <number>codigoCurso;

//VARIABLE
let estudiante: {nombre: string, curso: string};

estudiante.nombre = 'Jorge';
estudiante.curso = 'JS';

//TIPO DE DATO
let estudiante2 = `{"nombre": "Seba", "curso": "Java"}`

type Estudiante =  {nombre: string, curso: string};

let objetoEstudiante: Estudiante = <Estudiante>JSON.parse(estudiante2);
```
## Desestructruación
```typescript
const avenger = {
  nombre: 'Steve',
  clave: 'Capitan America',
  poder: 'Droga'
}

// Se extraen las propiedades
cost { nombre, clave, poder } = avenger;

// en lugar de avenger.nombre
console.log(nombre);

// se puede usar en parametros
const funcionExraer = ( { nombre, clave, poder }: any ) => {
  console.log(nombre);
}

extraer(avenger);

const avengers: string[] = ['Thor', 'Ironman', 'Spiderman'];

cost [ primero, segundo, tercero ] = avengers;

console.log(primero); // mostraria 'Thor'

// Se puede saltear posiciones
cost [ , , soloTercero ] = avengers;

console.log(soloTercero ); // mostraria 'Spiderman'

// se puede usar en parametros
const funcionExraer = ( [ , , soloTercero ]: string[] ) => {
  console.log(soloTercero );
}
```

## TypeScript Class Expression
 TS soporte definir los atributos de una clase con sus getters y setters en una linea
```typescript
export class Producto {
    constructor(public nombre:string, public precio:number);
}
```

## Interfaces
```js
interface ICurso{
  id: number;
  nombre: string;
  info?: string; //es opcional
}

let cursoJava: ICurso = {
  id: 1,
  nombre: 'Java',
  info: 'Curso de java'
}

let otroCurso: ICurso;

otroCurso = {
  id: 1,
  nombre: 'Angular'
//no es necesario info
}
```

## Archivos .d.ts
 Para generar el archivo package.json
```
npm init
```
 Para instalar un paquete (ejemplo lodash), se crea la carpeta node_modules y se guarda el modulo
``` 
npm install lodash --save
```
 Para instalar el archivo de tipos
``` 
npm install --save @types/lodash
```