## Repo el curso
https://github.com/luixaviles/edteam-especialidad-angular/tree/master/workshop-tienda-online

## Empezando

```
ng new curso-tienda --routing --prefix tienda --style css

cd .\curso-tienda\

ng add @angular/material
```

## Arquitectura
```
app
    ..../app.module.ts              Modulo principal
    ..../app-routing.module.ts      Rutas
    ..../app.component.ts|html|css  Componente principal 

    ..../shared:                    Carpeta cosas compartidas
        ..../shared.module.ts       Modulo compartido

        ..../material               Carpeta cosas de Material
        ..../material.module.ts          Modulo de Material

        ..../componentes:           Carpeta que aloja los componentes
            ..../login              Ejemplo elemento Login
                ..../login.component.ts|html|css
            ..../toolbar            Ejemplo elemento toolbar

        ..../models                 Elementos del modelo (son compartidos)
            ..../usuario.ts

    ..../productos                  Ejemplo carpeta para Modulo productos
    ..../productos.module.ts
    ..../productos-routing.module.ts
    ..../productos.component.ts|html|css

        ..../producto-lista         Funcionalidad listar de producto
        ..../productos-lista.component.ts|html|css

        ..../producto-agregar       Funcionalidad agregar de producto
        ..../producto-agregar.component.ts|html|css

        ..../producto-editar       Funcionalidad editar de producto
        ..../producto-editar.component.ts|html|css

        ..../producto-borrar       Funcionalidad borrar de producto (si fuera necesario)
        ..../producto-borrar.component.ts|html|css

        ..../shared:                    Carpeta cosas compartidas
            ..../componentes
                ..../producto-formulario
```

## Crear modulo shared
```
//--module app lo asocia en el app.module.ts
ng generate module shared --module app --dry-run
```
## Crear modulo material
```
//--module shared lo asocia en el shared.module.ts
ng generate module shared/material --module shared --dry-run
```
## Crear componente login (y carpeta componentes)
```
ng generate component shared/componentes/login --skip-tests --dry-run
```
## Crear interface Usuario (y la carperta modelos)
```
ng generate interface shared/modelos/usuario --dry-run
```
## Crear modulo Productos
```
ng generate module productos --routing --module app --dry-run
```

## Crear componente Productos
```
ng generate component productos --skip-tests --dry-run
```
## Crear componente Productos Lista
```
ng generate component productos/productos-lista --skip-tests --dry-run
```
## Crear interface Producto
```
ng generate interface productos/shared/entidades/producto --dry-run
```
## Crear servicio Producto
```
ng generate service productos/shared/servicios/producto --skip-tests
```
## Crear componente Producto Agregar
```
ng generate component productos/productos-agregar --skip-tests --dry-run
```
## Crear componente Toolbar
```
ng generate component shared/componentes/toolbar --skip-tests --dry-run
```
## Crear componente Producto Agregar
```
ng generate component productos/productos-editar --skip-tests --dry-run
```
## Crear componente Producto Borrar
```
ng generate component productos/productos-borrar --skip-tests --dry-run
```
## Crear componente Dialogo Confirmacion
```
ng generate component shared/componentes/dialogo-confirmacion --skip-tests --dry-run
```
## Crear interface Modelo paraDialogo Confirmacion
```
ng generate interface shared/modelos/dialogo-confirmacion-modelo --dry-run
```
## Crear servicio indicador de progreso
```
ng generate service shared/servicios/indicador-progreso --skip-tests
```
## Crear interceptor indicador de progreso
```
ng generate service shared/servicios/indicador-progreso-interceptor --skip-tests
```
## Crear componente indicador de progreso
```
ng generate component shared/componentes/indicador-progreso --skip-tests --dry-run
```
## Crear componente formulario compartido (unificado)
```
ng generate component shared/componentes/producto-formulario --skip-tests --dry-run 
```