# IIFE: Expresión de función ejecutada inmediatamente
Las expresiones de función ejecutadas inmediatamente (IIFE por su sigla en inglés) son funciones que se ejecutan tan pronto como se definen.

 Acá básicamente se declara una función, entre paréntesis para que sea una expresión e inmediatamente después se la ejecuta...
```javascript
(function () {
    statements
})();
```
 Como la siguiente función se encuentra en un async puede usar los await
```javascript
(async () => {
    const algoRta = await algoQueNecesitaEsperarse();
    console.log('Algo: ', algoRta );
})();
```