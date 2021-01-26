# Angular
https://gustavodohara.com/blogangular/banana-in-box-banana-la-caja/

## Estructura de un proyecto
* .editorconfig: Configuracion de editores
* .gitignore
* README.MD
* angular.json: Configuraciones por defecto para Angular CLI, incluye opciones de build, serve, test, etc
* package.json: Dependencias NPM
* src/: Codigo fuente (root-level)
* node_modules/: Provee los paquetes NPM
* tsconfig.json: Configuraciones para TypeScript
* tslint.json:: Configuraciones para TSLint (analicis estatico de codigo)
* app/: Contiene los archivos de componentes
* assets/: Contiene imagenes y otros archivos
* enviroments/: Contiene configuracion para entornos
* favicon.ico
* index.html: El archivo que se sirve cuando se visite el sitio (aca se inyenctan los js)
* main.ts: Punto de entrada de la app
* polyfills.ts: Provee scripts para soportar navegadores antiguos
* style.*: Estilos (CSS o SASS, etc)
* test.ts: Test

## Arranque básico
1) el main.ts ejecuta el app.module
```typescript
platformBrowserDynamic()
  .bootstrapModule(AppModule) //REFERENCIA AL AppModule
  .catch(err => console.error(err));
```
2) el app.module tiene el app.component
```typescript
  ...
  bootstrap: [AppComponent] //REFERENCIA AL AppComponent
})
export class AppModule { }
```

3) el app.component.ts tiene asociado como vista al app.component.html, al css, etc
```
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
```


## Que es un componente

```
ng generate component primercomponente
```

 Es una combinación de elementos
* Plantillas/Template (codigo html con Binding y Directivas)
* Estilos (CSS, SASS, etc)
* Clases Typescript (metodos, atributos, etc)
* Metadatos (Decoradores, funciones, propiedades para el framework)
* Archivos de testing (specs)

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'miapp-root',
  templateUrl: './app.component.html',
  stylesUrls: ['./app.component.css']
})
export class MiAppComponent {
  title = 'primera app angular';
}
```
## Ciclo de vida
* Constructor: Se ejecuta cuando un componente es inicializado (acá solo se realizaría la inyección de dependencia)
* ngOnChanges(): Se ejecuta cuando el valor de un input cambia o es asignado por primera vez
* ngOnInit(): Se ejecuta cuando angular ha desplegado los data property, o cuando el componente ha sido iniciado
* ngDoCheck(): Se ejecuta cada vez que algún evento se produce 
* ngAfterViewInit(): Cuando el contenido HTML ya ha sido renderizado
* ngOnDestroy(): Se ejecuta antes de que angular vaya a eliminar del DOM el componente en el que nos encontramos 

## Data Binding
 Enlaza un Componente con el DOM
* Componente -> PROPIEDADES -> DOM
* Componente <- EVENTOS <- DOM

## Interpolación 
 Otro tipo de Data Binding unidireccional, se sincroniza el backend (clase) con el front (plantilla)
```
//Template Expression van entre doble llaves
<div>Curso: {{ curso }}<div>
<div>{{'Curso: '+ curso }}<div>
<div>{{ 50+20*10 }}<div>
<div>{{ 'Curso: ' +  getNombreCurso() }}<div>
<div><img src="{{ imageURL }}></img><div>
```
## Property binding
 Propiedades de una clase
```
//Property binding van entre doble corchetes
//imagenCursoURL seria una propiedad de la clase
<img [src]="imagenCursoURL">

//deshabilitado seria una propiedad de la clase
<button [disabled]="deshabilitado">
 Boton
</button>

```

## Event binding
 Relacion entre plantilla->clase 

[Lista de eventos disponibles](https://developer.mozilla.org/en-US/docs/Web/events)
```
//Los eventos van entre parentesis
//(click) seria el evento objetivo
//onSave() seria el metodo de clase

<button (click)="onSave()">Save</button>

```


## Pipe
 Los pipes son pipes, como todo pipe pueden concatenarse

```
<p>Nombre Mayusculas {{ nombre | uppercase }}</p>
<p>Nombre Mayusculas Cortado {{ nombre | uppercase | slice:1:4 }}</p>
<p>Fecha de nacimiento {{ fecha | date }}</p>
<p>Fecha de nacimiento Minusculas {{ fecha | date | lowercase}}</p>
<p>Importe {{ importe | number : '1.2-2'}}</p>
```

### Pipes Custom
 Es una clase anotada con un @Pipe que implementa una interface PipeTransform
```
ng generate pipe iva
```

```typescript
@Pipe({
  name: 'iva'
})
export class IvaPipe implements PipeTransform {

  transform(value: number): number {
    return value*.21;
  }
}
```

## Directivas
 Son:
* Elementos HTML personalizados
* Atributos HTML personalizados
* Permiten extender el vocabulario HTML

 Hay directivas personalizadas y algunas propias del core del framework

```typescript
@Component({
 selector: 'mi-app',
```
```html
<body>
 <mi-app></mi-app>
</body>
```
### Directivas Estructurales
 Manipulan la estructura del DOM
* Agregan elementos
* Eliminan elementos
* Actaulizan elementos

 Ejemplos:
```
--*ngIf condicional
<div *ngIf="curso && curso.length > 0" class="name"> {{ curso.name }} </div>

--*ngFor iteracion, define un elemento para cada iteracion de la lista
<ul>
<li *ngFor="let elemento of elementos">{{elemento.nombre}}</li>
</ul>
```
#### ng.container
 No ocupa espacio en el DOM, permite tomar decisiones
```
<ng-container *ngIf="condicion"/>
```

## Propiedad @input
 En caso de una anidacion de componentes, el @Input (un decorador) permite pasar datos del componente padre al componente hijo
```html
--prop es la variable compartida
<parent-component>
    <child-component [curso]="elCurso"></child-component>
</parent-component>
```
 Ahora la variable curso es capaz de ver la variable curso del componente padre
```typescript
@Input()
curso: Curso;
```

## Propiedad @Output y eventemitter
  En caso de una anidacion de componentes, el @Output (un decorador) permite pasar datos del componente hijo al componente padre
```html
--prop es la variable compartida
<parent-component>
    <child-component [curso]="elCurso"
                     (eventoEnHijo)="metodoEnPadre($event)"></child-component>
</parent-component>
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

## Módulos
 Agrupan conjuntos de características, permite
* Configurar el inyector y el compilador para organizar contenido relacionado
* Es una clase TypeScript marcada como @NgModule
* Consolidan componentes, directivas y pipes en bloques
* Se suelen enfocar en features, un dominio o una colección común (o utilitarios) 
* Se pueden agregar servicios
* Se pueden cargar al inicio o usando estrategias como lazy loading (carga asíncrono con el router)

```typescript
@NgModule({ //Decorador parte del framework
//Se declaran componentes, directivas y pipes que forman parte del modulo
  declarations: [
    AppComponent,
    CoursesListComponent,
    CoursesActionComponent
 ],
//Se declaran dependencias que necesite el modulo
 imports: [
    BrowserModule,
    FormsModule
 ],
//Se declaran los servicios que el modulo vaya a necesitar 
 providers: [CoursesService],
 bootstrap: [AppComponent]
})
export class AppModule {}
```

## Servicios
 Es una clase con un propósito bien definido, debe ser especifico y hacerlo bien.
[Architecture Services](https://angular.io/guide/architecture-services)
```
ng generate service cursos
```
 Esto crearia cursos.service.ts
```
@Injectable({
    providedIn: 'root'
})
export class CursosService {
```
 La propiedad providedIn: root esta indicando que el modulo se inyecte a nivel raíz, o sea esta disponible para todos los modulos de la app.
 Va a ser una sola instancia (singleton).

## Buenas practicas en Angular
[Style Guide](https://angular.io/guide/styleguide)


## Asincronia
 JavaScript corre en un solo hilo. Otros eventos se manejan usando asynchronous non-blockin I/O model
* Codigo JS se ejecuta de manera secuencial
* Operaciones I/O no son secuenciales

## Promesas
 No son mas que objetos que representan la abstraccion del resultado de una operacion asincrona(futura). 

 Dicho resultado puede estar disponible ahora o en un futuro
* Puede contener un resultado valido
* Puede contener un error
* Pueden concatenarse

```javascript
const promesa = new Promise((resolve, reject) => {
  resolve('1) Exito');
  reject('1) Hubo un error');
});

const promesaDos = new Promise((resolve, reject) => {
  resolve('2) Exito');
  reject('2) Hubo un error');
});

promesa.then((mensaje)=>{
  console.log('A Then ', mensaje);
  return promesaDos;
}).then((mensajeDos)=>{
  console.log('B Then ', mensajeDos);
}).catch((error)=> {
  console.log('A Catch ', error);
});
```


### Links
https://platzi.com/desarrollo-angular/

https://ed.team/especialidades/angular

[Curso de Angular (arquitecturajava)](https://cursos.arquitecturajava.com/courses/enrolled/632582)

[Tour of Heroes](https://angular.io/tutorial)
