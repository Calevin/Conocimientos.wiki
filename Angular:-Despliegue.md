## Pre Prod
```
// crea carpeta dist 
ng build

// ahora esa carpeta se puede desplegar
// usando el plugin de node http-server
cd dist
http-server -o
```

## Prod
 Primero modificar el archivo environment.ts a prod
```
ng build --prod
// en la carpeta dist se puede ver con se cambian los nombres
// para prevenir que se usen versione cacheadas
```

## Despliegue en servidor apache
 Usar environment.prod.ts
```
ng build --prod
```
 Revisar el index.html en
```
<base href="">
```
 Revisar en app-routing.module.ts el useHash: true
```typescript
@NgModule({
  imports: [
    RouterModule.forRoot( routes, { useHash: true } )
  ], 
```

## Links
https://www.cs.virginia.edu/~up3f/cs4640/supplement/angular-deployment.html