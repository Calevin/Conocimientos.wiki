# Angular: Estructuración de un proyecto
https://github.com/OpenWebinarsNet/angular-project-structure
## Guia
La carpeta containers contiene las vistas completas, la pantalla home, la pantalla del listado, es decir, los componentes a los que llevan las rutas y esas vistas, van a estar integradas por distintos componentes, los almacenados en la carpeta components, pensados para ser reutilizables en lugar de integrados directamente en una vista. Esto te añade un plus de modularidad en el proyecto.

## proyecto/app-routing.module.ts
```typescript
const routes: Routes = [
  { path:"", redirectTo:"public/login"},

  { path: "public", 
  // lazy loading
  loadChildren: () => import('./public/public.module').then(m => m.PublicModule)
  },

  { path: "admin", 
  loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule)
  },

  { path: "intranet", 
  loadChildren: () => import('./intranet/intranet.module').then(m => m.IntranetModule)
  }
]


@NgModule({
  imports: [RouterModule.forRoot(routes)], // IMPORTANTE ACA VA forRoot
  exports: [RouterModule]
})
export class AppRoutingModule { }
```
---
## proyecto/src/app/
### admin (en el routing dar acceso para admins)
* admin-routing.module.ts
* admin.component.html
* admin.component.ts
* admin.module.ts
#### admin/dashboard
#### admin/users
* users-routing.module.ts
* users.module.ts

#### admin/users/components
#### admin/users/containers
#### admin/users/containers/user-list
* user-list.component.html
* user-list.component.ts
#### admin/users/containers/user-detail
* user-detail.component.html
* user-detail.component.ts

---
### core
---
### intranet (en el routing dar  acceso para usuarios logeados)
---
#### models
* user.ts 
---
#### shared
 Aca deberian importarse la mayoría de módulos, y no directamente en app.module, y el shared se importa en todos lados
* shared.module.ts
```typescript
@NgModule({
  imports: [
    AppRoutingModule,
    FormsModule,
    HttpClientModule,
    MiMaterialModule
  ],
```
#### shared/auth
 Servicios de autenticación
#### shared/components
 Componentes compartidos
---
### public (en el routing dar  acceso publico)
 Con los siguientes archivos separo la vista de la parte publica del resto
* public-routing.module.ts
```typescript
const routes: Routes = [
  //la ruta raiz del modulo
  { path:"", component: PublicComponent,
    children: [
        { path:"", redirectTo:"login", pathMatch:"full"},
        { path: "login", loadChildren: () => import('./login/login.module').then(m => m.LoginModule)},
    ]
  },
];

@NgModule({
  imports: [RouterModule.forChild(routes)], //IMPORTANTE ACA VA forChild
  exports: [RouterModule]
})
export class PublicRoutingModule { }
```
* public.component.html
```html
<router-outlet></router-outlet>
```
* public.component.ts
* public.module.ts
```typescript
@NgModule({
  declarations: [
    PublicComponent
```
#### public/home
#### public/home/components
#### public/home/containers

#### public/login 
* login-routing.module.ts
```typescript
const routes: Routes = [
  //la ruta raiz del modulo
  { path:"", redirectTo:"login", pathMatch:"full"}
  { path:"login", component: LoginComponent }
];
```
* login.module.ts
* login.service.ts
#### public/login/components

#### public/login/containers
 Todos los containers del sector login
#### public/login/containers/login  
* login.component.html
* login.component.ts



