# IIFE: Expresión de función ejecutada inmediatamente
Las expresiones de función ejecutadas inmediatamente (IIFE por su sigla en inglés) son funciones que se ejecutan tan pronto como se definen.

```javascript
(function () {
    statements
})();
```

```javascript
(async () => {
    const algoRta = await algoQueNecesitaEsperarse();
    console.log('Algo: ', algoRta );
})();
```