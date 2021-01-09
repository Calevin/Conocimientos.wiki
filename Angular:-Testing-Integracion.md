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