## Crear componente para testear
```typescript
import { TestBed, ComponentFixture } from '@angular/core/testing';
import { MedicoComponent } from './medico/medico.component';

describe('Medico Component', () => {

    let componente: MedicoComponent;
    let fixture: ComponentFixture<MedicoComponent>;

    beforeEach( ()=> {
        TestBed.configureTestingModule({
            declarations: [ MedicoComponent ]
        });

        fixture = TestBed.createComponent( MedicoComponent )
        componente = fixture.componentInstance;
    });
});
```

## Crear componente con servicio inyectado
```typescript
import { TestBed, ComponentFixture } from '@angular/core/testing';
import { MedicoComponent } from './medico.component';
import { MedicoService } from './medico.service';
import { HttpClientModule } from '@angular/common/http';


describe('Medico Component', () => {

    let componente: MedicoComponent;
    let fixture: ComponentFixture<MedicoComponent>;

    beforeEach( ()=> {
        TestBed.configureTestingModule({
            declarations: [ MedicoComponent ],
            providers: [ MedicoService ],
            imports: [ HttpClientModule ]
        });

        fixture = TestBed.createComponent( MedicoComponent )
        componente = fixture.componentInstance;
    });

    it('Debe crearse ok', () => {

        expect( componente ).toBeTruthy();

    });
});
```

## Evaluar contenido dentro del html

export class IncrementadorComponent implements OnInit {
 Componente
```typescript
export class IncrementadorComponent implements OnInit {

  @Input('nombre') leyenda: string = 'Leyenda';
```
 HTML
```html
<h3>
    {{ leyenda }} - {{ progreso }}
</h3>
```
 Prueba
```typescript
    it('Debe mostrar la leyenda', () => {
        component.leyenda = 'Test';

        fixture.detectChanges(); // dispara la deteccion de cambios

        const elem: HTMLElement = fixture.debugElement.query( By.css('h3') ).nativeElement;

        expect( elem.innerHTML ).toContain( 'Test' );

    });
```

## Evaluar contenido input (ejemplo esperar fixture)
 Componente
```typescript
  cambiarValor( valor: number ) {

    if ( this.progreso >= 100 && valor > 0 ) {
      this.progreso = 100;
      return;
    }

    if ( this.progreso <= 0 && valor < 0 ) {
      this.progreso = 0;
      return;
    }

    this.progreso = this.progreso + valor;

    this.cambioValor.emit( this.progreso );

  }
```
 HTML
```html
    <input #txtProgress 
        type="number" 
        class="form-control" 
        name="progreso" 
        [(ngModel)]="progreso" 
        (ngModelChange)="onChanges($event)" 
        min="1" max="100">
```

 Prueba
```typescript
    it( ' Mostrar input el valor nuevo', () => {

        component.cambiarValor(5);

        fixture.detectChanges(); // dispara la deteccion de cambios

        fixture.whenStable().then( () => {
            const input = fixture.debugElement.query( By.css('input') ).nativeElement;

            expect( input.value ).toBe( '55' );
    
        })
    });
```

## Confirmar que elementos HTML tengan eventos deseados
 HTML
```html
    <span class="input-group-btn">
    <button class="btn btn-primary" type="button" (click)="cambiarValor(-5)">
        <i class="mdi mdi-minus"></i>
    </button>
  </span>

    <input #txtProgress 
        type="number" 
        class="form-control" 
        name="progreso" 
        [(ngModel)]="progreso" 
        (ngModelChange)="onChanges($event)" 
        min="1" max="100">

    <span class="input-group-btn">
      <button class="btn btn-primary" type="button" (click)="cambiarValor(+5)">
          <i class="mdi mdi-plus"></i>
      </button>
    </span>
```
 Prueba
```typescript
    it( ' Incrementar/Decrementar al hacer click', () => {

        const botones: DebugElement[] = fixture.debugElement.queryAll( By.css('.btn-primary') );

        expect( botones.length ).toBe(2);

        botones[0].triggerEventHandler('click', null); // Se simula el click del primer boton

        expect( component.progreso ).toBe(45);

        botones[1].triggerEventHandler('click', null); // Se simula el click del segundo boton

        expect( component.progreso ).toBe(50);
        
    });
```

## Confirmar que elementos HTML cambian al ejecutar click
 Prueba
```typescript
    it( ' Decrementar cambia leyenda', () => {
        const botones: DebugElement[] = fixture.debugElement.queryAll( By.css('.btn-primary') );

        expect( botones.length ).toBe(2);
        
        botones[0].triggerEventHandler('click', null); // Se simula el click del primer boton

        fixture.detectChanges(); // dispara la deteccion de cambios

        fixture.whenStable().then( () => {
            const elem: HTMLElement = fixture.debugElement.query( By.css('h3') ).nativeElement;
            expect( elem.innerHTML ).toContain( '45' );
        });
    }); 

    it( ' Incrementar cambia leyenda', () => {
        const botones: DebugElement[] = fixture.debugElement.queryAll( By.css('.btn-primary') );

        expect( botones.length ).toBe(2);
        
        botones[1].triggerEventHandler('click', null); // Se simula el click del segundo boton

        fixture.detectChanges(); // dispara la deteccion de cambios

        fixture.whenStable().then( () => {
            const elem: HTMLElement = fixture.debugElement.query( By.css('h3') ).nativeElement;
            expect( elem.innerHTML ).toContain( '55' );
        });
    });
```

## Comprobar directiva
 HTML
```html
<router-outlet></router-outlet>
```
 Prueba
```typescript
import { TestBed } from '@angular/core/testing';
import { RouterTestingModule } from '@angular/router/testing';
import { AppComponent } from './app.component';
import { By } from '@angular/platform-browser';
import { RouterOutlet } from '@angular/router';

describe('AppComponent', () => {
  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [
        RouterTestingModule // PARA TESTEAR EL MODULO ROUTER
      ],
      declarations: [
        AppComponent
      ],
    }).compileComponents();
  });
  it('Debe tener router-outlet', () => {

    const fixture = TestBed.createComponent( AppComponent );

    const debugElement = fixture.debugElement.query( By.directive( RouterOutlet ) );

    expect( debugElement ).not.toBeNull();
  });
});
```
## Comprobar directiva routerLink
 HTML
```html
<a routerLink="/medicos">Medicos</a>
```
 Prueba
```typescript
  it('Comprobar ruta medicos', () =>{
    
    const fixture = TestBed.createComponent( AppComponent );

    const debugElement: DebugElement[] = fixture.debugElement.queryAll( By.directive( RouterLinkWithHref) );
    console.log(debugElement[0].attributes );
    expect( debugElement[0].attributes['routerLink'] ).toBe('/medicos');

  });
```
