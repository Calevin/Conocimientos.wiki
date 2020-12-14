# Angular: Estructuración de un proyecto

```
ng new proyecto
```
## proyecto/src/app/
### admin (en el routing dar acceso para admins)
### core
#### intranet (en el routing dar  acceso para usuarios logeados)
#### models
* user.ts 
#### shared
 Aca deberian importarse la mayoría de módulos, y no directamente en app.module
* shared.module.ts

#### shared/auth
 Servicios de autenticación
#### shared/components
 Componentes compartidos

### public (en el routing dar  acceso publico)
* public-routing.module.ts
* public.component.html
* public.component.ts
* public.module.ts
#### public/home
#### public/login 


