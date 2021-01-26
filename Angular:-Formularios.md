# Angular: Formularios

## Tipos
* Template-driven forms: Angular infiere el "Objeto Formulario" desde el DOM
* Reactive forms: El "Objeto Formulario" se crea programáticamente y se sincroniza con el DOM

## Template-driven forms
 Características
* Angular infiere el "Objeto Formulario" desde el DOM
* Formularios simples
* Lógica de formulario básico
* Fáciles de agregar
* Agregan los mismos atributos de validación que un form HTML nativo
* Angular usa directivas para hacer coincidir estos atributos con funciones de validación del propio framework

## Estado del formulario
 Angular permite verificar el estado de un formulario
| Estado del formulario    | Verdad      | False     |
|--------------------------|:-----------:|:---------:|
| Ha sido visitado (foco)? | touched     | untouched |
| Ha sido modificado?      | dirty       | pristine  |
| Es válido?               | valid       | invalid   |

```html
<div class="card-body">
    <form #miFormulario="ngForm">
        <input type="text" [(ngModel)]="variableNombre" #name="ngModel" required></input>
    </form>
    <div>
        <pre>
            Es valido: {{miFormulario.form.valid}}
        </pre>
    </div>
</div>
```
```typescript
export class MiComponente {
    //Captura del formulario (ngForm) 
    //Via la variable de plantilla
    @ViewChild('form') form: FormControl; 

    onSubmit() {
        if(this.form.valid){
            //LOGICA, ENVIAR A UN SERVICIO, ETC
            //reicinia el form
            this.form.reset();
        }
    }
}
```
### [FormControl](https://angular.io/api/forms/FormControl)
 Es un objeto que permite saber el valor y el estado de un control de formulario. Implementa la mayor parte de la funcionalidad basica para acceder al valor, estado de validación, interacciones de usuario y eventos.

### ngModel y el two-way data binding
 Nos aseguramos que cada vez que el usuario modifique la plantilla estos se envíen a la clase
```html
<div class="card-body">
    <form #miFormulario="ngForm">
        <input type="text" [(ngModel)]="miModelo.unAtributo" #name="ngModel"></input>
    </form>
</div>
```
```typescript
export class MiComponente {
    miModelo: unaClase {
        unAtributo: string
    } 
}
```
 Ejemplo campo mail con FormControl
```html
<!-- component.component.html -->
<input type="email" [formControl]="emailField">
{{ emailField.valid }} <!-- Imprime true o false si el input es válido -->
```html
 Componente
```typescript
// component.component.ts
export class Component implements OnInit {
  emailField: FormControl;
  constructor() {
    this.emailField =  new FormControl('', [
      Validators.required,
      Validators.maxLength(50),
      Validators.minLength(4),
      Validators.email,
      Validators.pattern(/^[a-zA-Z0-9._-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,6}$/)
    ]);
  }
}
```
## Reactive forms
* El "Objeto Formulario" se crea con typescript y se sincroniza con el DOM
* Proveen un enfoque basado en modelos de datos para el manejo de entradas de usuario

1) Importarlo
```typescript
import { ReactiveFormsModule } from '@angular/forms';

@NgModule({
  imports: [
    //otros imports
    ReactiveFormsModule
  ],
})
export class MiAppModule {
```
2) Usarlo en un Componente
```typescript
import { Component } from '@angular/core';
import { FormControl } from '@angular/forms';

@Component({
  //...
})
export class MiComponenteReactivo {
    //FormControl: bloque basico que forma parte de un formulario
    nombre = new FormControl('');
}
```
3) Template
```html
<label>
    Nombre:
    <input type="text" [formControl]="name">
</label>
```

## Usando el Form Builder
```typescript
// IMPORTARLO
import { FormBuilder, FormGroup, Validators } from '@angular/forms';

// INYECTARLO EN EL CONSTRUCTOR
 constructor(private fb: FormBuilder) {}

// USARLO:
ngOnInit() {
  this.user = this.fb.group({
    name: ['', [Validators.required, Validators.minLength(2)]],
      password: ['', Validators.required],
      passwordRepeat: ['', Validators.required]
  });
}
```
### Links
[FormControl y FormGroup](https://codingpotions.com/angular-formularios)

[How to validate a reactive form in Angular 9 using model-driven approach.](https://zeroesandones.medium.com/how-to-validate-a-reactive-form-in-angular-9-using-model-driven-approach-aaecc4fface5)