# WebPack
(webpack is an open-source JavaScript module bundler)

 Para empaquetar todo en único archivo JS, resolviendo orden de dependencias entre otra cosas...

## TypeScript
 WebPack requiere la extensión tsloader para poder generar el bundle JS
```
//crear el package.json
npm init --yes
//instalar webpack (se agregan como dependencias al package.json)
npm install webpack webpack-cli ts-loader
//se requiere el ts.config.json y typescript
npm install typescript
//crear archivo webpack.config.js

//finalmente
npm start
//esto generaria en /dist/build un archivo bundle.js
```
comprobrar a mano
```html
<html>
  <head>
    <script type="test/javascript" src="dist/build/bundle.js"></script>
  <head>
  <body>
  </body>
</html>
```