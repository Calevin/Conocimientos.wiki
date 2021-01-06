
## Propiedad @input
 En caso de una anidacion de componentes, el @Input (un decorador) permite pasar datos del componente padre al componente hijo
```html
--prop es la variable compartida
<parent-component>
    <child-component [curso]="elCurso"></child-component>
    <other-child-component [valor]="15"></other-child-component>
</parent-component>
```
 Ahora la variable curso es capaz de ver la variable curso del componente padre
```typescript
//child-component
@Input()
curso: Curso;
```

```typescript
//other-child-component
@Input('valor')
progreso: number;
```

## Propiedad @Output y eventemitter
  En caso de una anidacion de componentes, el @Output (un decorador) permite pasar datos del componente hijo al componente padre
```html
<parent-component>
    <child-component [curso]="elCurso"
                     (eventoEnHijo)="metodoEnPadre($event)"></child-component>
</parent-component>
```
 en child-component
```html
<button type="button" 
  (click)="editarCurso("curso")>
</button>
```
child-component
```typescript
@Output()
eventoEnHijo: EventEmitter<Curso> = new EventEmitter<Curso>(); //de @angular/core

editarCurso(curso: Curso) {
    //propagando el objeto curso hacia el componente padre
    this.eventoEnHijo.emit(curso);
}
```
parent-component
```typescript
metodoEnPadre(curso: Curso){
    console.log('metodoEnPadre', curso);
}
```


## @ViewChild
 Al acceder a #filtro accedemos al elemento input
```
--Template reference variable
<input #filtro type="texto"/>
```

```typescript
@ViewChild('filtro', {static: false})
filtro: ElementRef;

ngAfterViewInit(){
//se usa este metodo para esperar que el elemento este renderizado
  this.fitro.nativeElement.value = 'Angular';
}
```