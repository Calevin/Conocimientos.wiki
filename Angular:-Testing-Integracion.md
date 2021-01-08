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