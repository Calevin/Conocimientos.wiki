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
  const medicos =  ['med1', 'med2', 'med3'];

  // guardo el spy en una variable para comprobar que se llamo
  const espia = spyOn( servicio, 'getMedicos' ).and.callFake( () => {
    return medicos;
});

 coso.metodo(); //aca adentro se estaria llamando al servicio.getMedicos

 // comprobacion
 expect( coso.medicos.length ).toBeGreaterThan(0);

 // Se puede comprobar que un metodo haya sido llamado
 expect( espia ).toHaveBeenCalled();
```

### Spy simular retorno
 Con returnValue del spyOn se puede simular un retorno
```typescript
    it('Se agrega medico', () => {
        expect( componente.medicos.length ).toEqual(0);

        const medico = 'medAgregado';

        const espia = spyOn( servicio, 'agregarMedico' )
                        .and.returnValue( from( [ medico ]));

        componente.agregarMedico(); // Aca se llama al metodo agregarMedico del servicio

        expect( espia ).toHaveBeenCalled();
        expect( componente.medicos.length ).toBeGreaterThan(0);
    });
```

### Spy simular exception
```typescript
    it('Agregar devuelve error', () => {

        const miError = 'Error test';

        const espia = spyOn( servicio, 'agregarMedico' )
                        .and.returnValue( throwError( miError ) );

        componente.agregarMedico();

        expect( espia ).toHaveBeenCalled();
        expect( componente.mensajeError ).toBe(miError);
    });    
```
### Spy simular confirmacion del usuario

```typescript
    it('Borrar simulando confirmacion', () => {
        // Aca se simula que el usuario puse aceptar en el confirm
        spyOn( window, 'confirm' ).and.returnValue(true);

        const espia = spyOn( servicio, 'borrarMedico' )
                        .and.returnValue( EMPTY );

        componente.borrarMedico('1');

        expect( espia ).toHaveBeenCalledWith('1');
        
    });

    it('Borrar simulando NO confirmacion', () => {
        // Aca se simula que el usuario puse NO aceptar en el confirm
        spyOn( window, 'confirm' ).and.returnValue(false);

        const espia = spyOn( servicio, 'borrarMedico' )
                        .and.returnValue( EMPTY );

        componente.borrarMedico('1');
        // con el .not confirmamos que no se haya llamado al metodo
        expect( espia ).not.toHaveBeenCalledWith('1');
        
    });
```

### Links
[How to unit test your Angular 9 application using karma testing framework.](https://zeroesandones.medium.com/how-to-unit-test-your-angular-9-application-using-karma-testing-framework-o-6eefb743bca7)

[Tests unitarios, de integración y de aceptación en Angular con Jasmine, Karma y Protractor](https://www.adictosaltrabajo.com/2017/06/13/tests-unitarios-de-integracion-y-de-aceptacion-en-angular-con-jasmine-karma-y-protractor/)