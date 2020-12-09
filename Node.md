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