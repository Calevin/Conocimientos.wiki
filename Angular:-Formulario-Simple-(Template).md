
## Ejemplo
```html
<form  (ngSubmit)="submit()"  #usuarioForm="ngForm">
    <div  class="form-group">
        <label  for="usuario">Nombre</label>
        <input  type="text"  [(ngModel)]="usuario.nombre"
            name="nombre"  #nombre="ngModel"  required  minlength="4">
        <div  *ngIf="nombre.invalid && nombre.dirty"  class="alert">
            <div  *ngIf="nombre.errors.required">Campo requerido</div>
            <div  *ngIf="nombre.errors.minlength">Mínimo 4 caractéres</div>
        </div>
    </div>
    <button  type="submit"  class="button"
        [disabled]="!usuarioForm.form.valid">Submit</button>
</form>
```

## Validación
La validación en formularios de Plantilla se realiza de la misma forma que la validación en cualquier
formulario de HTML.
Angular usa directivas para unir esos atributos con sus funciones de validación, ejemplos:
* required
* minlenght
* forbiddenName
