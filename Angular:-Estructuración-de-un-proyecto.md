# Angular: Estructuración de un proyecto

```
ng new proyecto
```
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
 Aca deberian importarse la mayoría de módulos, y no directamente en app.module
* shared.module.ts

#### shared/auth
 Servicios de autenticación
#### shared/components
 Componentes compartidos
---
### public (en el routing dar  acceso publico)
 Con los siguientes archivos separo la vista de la parte publica del resto
* public-routing.module.ts
* public.component.html
* public.component.ts
* public.module.ts
```
@NgModule({
  declarations: [
    PublicComponent
```
#### public/home
#### public/home/components
#### public/home/containers

#### public/login 
* login.module.ts
* login.service.ts
#### public/login/components

#### public/login/containers 
* login.component.html
* login.component.ts



