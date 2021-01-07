## Correr test
```
ng test

// Para ver cobertura
ng test --code-coverage
```
 Jasmine ejecuta las pruebas en los archivos *.specs.ts

## Esqueleto test
```typescript

describe( 'Conjunto de test', () => {
  it( 'Se espera string', () => {
    // Se ejecuta metodo a testear
    const retorno = funcionAtestear( 'mensaje');

    // Comprobacion
    expect( typeof retorno ).toBe('string');
  } 
}); // Agrupar pruebas
```

## Ciclo de vida
* beforeAll()
* beforeEach()
* afterAll()
* afterEach()