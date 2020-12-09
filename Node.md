# Node
## Express.js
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
import * as express from "express";

const app:express.Application = express()
const port = 3000

var listaFacturas=[];

listaFacturas.push({"numero":"1","concepto":"producto1","importe":100});
listaFacturas.push({"numero":"2","concepto":"producto2","importe":200});
listaFacturas.push({"numero":"3","concepto":"producto3","importe":300});
listaFacturas.push({"numero":"4","concepto":"producto4","importe":400});

app.get('/facturas', function (req:express.Request, res:express.Response) {
    //console.log(req);
    res.send(listaFacturas);
  });

app.listen(port, () => {
  console.log(`Example app listening at http://localhost:${port}`);
});

```