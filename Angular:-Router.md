# Angular: Router
 Es la herramienta de Angular que nos permite cambiar de vistas (activas) mediante rutas

## Agregar la ruta
Agregar la ruta y su componente en AppRoutingModule
```
const routes: Routes = [
  { path:"lista", component:ListaProductosComponent}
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
```
//Importar la clase necesaria
import { Router } from '@angular/router';
//inyectar el router
constructor(public servicio:ProductosRESTService, public router:Router) { 
//Usar el router
this.router.navigate(['/lista']);
/...
```