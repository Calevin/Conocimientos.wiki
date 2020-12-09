### Ejemplo 
 Usando interpolación y pipe con una lista
```html
<pre>
    {{ listaDatos | json}}
</pre>
```
 Usando tap en el pipe de un observable
```typescript
  this.datoService.getDatos()
    .pipe(
      // Para debuggear
      tap(cursos => console.log('algo util') ),
```