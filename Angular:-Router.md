# Angular: Router
 Es la herramienta de Angular que nos permite cambiar de vistas (activas) mediante rutas

## Urls por Defecto
```typescript
const routes: Routes = [
  //HOME
  { path:"", redirectTo:"/lista", pathMatch:"full"},

  { path:"error", component:ErrorRutaComponent},

  //OTRAS RUTAS DESPUES AGREGAR EL MANEJO DE OTRAS RUTAS

  { path:"**", redirectTo:"/error", pathMatch:"full"}
```

## Agregar la ruta
Agregar la ruta y su componente en AppRoutingModule
```typescript
const routes: Routes = [
  { path:"", redirectTo:"/lista", pathMatch:"full"},
  { path:"lista", component:ListaProductosComponent},
  { path:"formularioEdicion/:categoria", component:FormularioProductosEdicionComponent }
];
```
app.component.html debe tener:
```
<router-outlet></router-outlet>
```
## Ejemplo via boton
```
<a [routerLink]="['/lista']">Lista</a>
```
## Ejemplo en backend
```typescript
//Importar la clase necesaria
import { Router } from '@angular/router';
//inyectar el router
constructor(public servicio:ProductosRESTService, public router:Router) { 
//Usar el router
this.router.navigate(['/lista']);
// se pueden pasar parametro
this.router.navigate(['/formularioEdicion', producto.categoria]);
```

## Uso de parametros
```typescript
constructor(public servicio:ProductosRESTService, public route:ActivatedRoute) { }

// uso obteniendo el valor de un parametro "id"
  ngOnInit(): void {
    this.route.paramMap.subscribe((parametros)=>{ 
      const idParam:any=parametros.get("id");

      console.log(idParam);
```
 En caso de necesitar un parametro de una ruta "padre, usar .parent antes del params
```typescript
  ngOnInit(): void {
    this.route.parent.paramMap.subscribe((parametros)=>{ 
```

## Guards
 Guards es una extensión del router que permite controlar el acceso al mismo

## Child
```typescript
const routes: Routes = [
  { path:"", redirectTo:"/lista", pathMatch:"full"},
  { path:"padre", component:PadreComponent, children: [
    {
        path:"hijoUno", component:HijoUnoComponent // ruta: /padre/hijoUno
    },
    {
        path:"hijoDos", component:HijoDosComponent // ruta: /padre/hijoDos
    },
    {
        path:"", redirectTo:"/padre", pathMatch:"full" // cualquier otra cosa re dirige al padre
    }
    ]
  }
];
```
 En componente padre (para que se "inyecten" los hijos segun el caso)
```html
<router-outlet></router-outlet>
```

### Links
[Angular Router (dzone)](https://dzone.com/articles/angular-router-1)

[How to create navigation in Angular 9 Application using Angular Router](https://zeroesandones.medium.com/how-to-create-navigation-in-angular-9-application-using-angular-router-6ee3ff182eb6)