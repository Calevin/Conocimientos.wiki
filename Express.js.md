# Express.js
## Instalacion
 Es un framework MVC
```
//generar package.json
npm init --yes
//instalar exprees
npm install express
//Ejecutar hello word
//https://expressjs.com/es/starter/hello-world.html
node servidor.js
```
### Version JavaScript
servidor.js
```javascript
const express = require('express')
const app = express()
const port = 3000

listaFacturas=[];

listaFacturas.push({"numero":"1","concepto":"producto1","importe":100});
listaFacturas.push({"numero":"2","concepto":"producto2","importe":200});
listaFacturas.push({"numero":"3","concepto":"producto3","importe":300});

app.get('/facturas', (req, res) => {
  res.send(listaFacturas);
})

app.listen(port, () => {
  console.log(`Example app listening at http://localhost:${port}`);
});

```
### Version TypeScript
servidor.ts
```
//Instalar tipos
npm install @types/express
//ejecutarlo como
ts-node .\servidor.ts
```
```typescript
export class Factura {
    constructor(private _numero:number, public _concepto:string, public _importe:number){
    }
}
```
```typescript
//const express = require('express')
import * as express from "express";
import { Factura } from "./factura"
const app:express.Application = express()
const port = 3000

var listaFacturas:Factura[]=[];

listaFacturas.push(new Factura(1, "producto1", 100));
listaFacturas.push(new Factura(2, "producto2", 200));
listaFacturas.push(new Factura(3, "producto3", 300));
listaFacturas.push(new Factura(4, "producto4", 400));

app.get('/facturas', function (req:express.Request, res:express.Response) {
    res.send(listaFacturas);
  });

app.listen(port, () => {
  console.log(`Example app listening at http://localhost:${port}`);
});

```