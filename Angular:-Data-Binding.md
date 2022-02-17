
## Concepto
Data Binding en Angular resuelve el "enlace" de información entre el componente y el HTML

## Tipos
* Desde el componente al DOM con ```{{ }}```
* Desde el componente al DOM con ```[ ]```
* Desde el DOM al componente con ```( )```
* Two-way data-binding ```[( )]```

## Desde el componente al DOM
Se mostrará el valor del atributo o método en el DOM

Interpolación:
```js
{{ user.name }}
```

La siguiente opción solo es válida para enlazar un valor con una propiedad/atributo de una etiqueta HTML 

Enlace de propiedad:
```html
<img [src]="user.avatar" >
```

## Desde el DOM al componente 
Lanza eventos del DOM y ejecuta un método cuando se lance dicho evento
```html
<button type="button" (click)="miMethod(param)>Action</button>"
```

## Double data-binding
* Propiedad [(ngModel)]
* Se utiliza en etiquetas del tipo input

```html
<app-sizer [(size)]="fontSizePx"></app-sizer>
```
