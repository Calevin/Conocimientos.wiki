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

## Spies
 Ejemplo de simular la respuesta de un metodo que retorna un array de string
```typescript
  const medicos =  ['med1', 'med2', 'med3']
  spyOn( servicio, 'getMedicos' ).and.callFake( () => {
    return medicos;
});

 coso.metodo(); //aca adentro se estaria llamando al servicio.getMedicos

 // comprobacion
 expect( coso.medicos.length ).toBeGreaterThan(0);

```
