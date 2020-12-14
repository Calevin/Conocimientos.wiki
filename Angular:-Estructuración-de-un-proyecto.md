# Angular: Estructuración de un proyecto

```
ng new proyecto
```
## proyecto/src/app/
### admin
### core
#### models
* user.ts 
#### shared
 Aca deberian importarse la mayoria de modulos, y no directamente en app.module
* shared.module.ts

#### shared/auth
 Servicios de autenticación
#### shared/components
 Componentes compartidos

### public
