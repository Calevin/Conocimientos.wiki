# Angular: Formularios

## Tipos
* Template-driven forms:
* Reactive forms: 

## Template-driven forms
 Características
* Formularios simples
* Lógica de formulario básico
* Fáciles de agregar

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