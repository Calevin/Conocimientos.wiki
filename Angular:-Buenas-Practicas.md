https://github.com/OpenWebinarsNet/Angular-buenas-practicas
## Estructuras de carpetas
Cuatro principales carpetas para estructurar nuestro código:
```
// VISTAS DEL PROYECTO
// POR EJEMPLO UNA APP CON 2 LAYOUTS/MODULOS DISTINTOS:
....components
    ....login
        ....components
        ....layout
    ....weather
        ...components
        ....layout

// FUNCIONALIDAD "GENERICA" (SE PODRIAN LLEVAR A OTRA APP SIN PROBLEMAS)
....core
    ....authorization
    ....cache
    ....functions
    ....localization

// SERVICIOS (MODULO GLOBAL INYECTABLE)
....services
    ....weather-service
        ....models
            ....forecast.model.ts
            ....weather.model.ts
        ....weather-service.module.ts


// CONTROLES GENERICOS (SE PODRIAN LLEVAR A OTRA APP SIN PROBLEMAS)
....ui-controls
    ....dialogs
    ....directives
    ....form-controls
    ....material
    ....pipes
```

## Orden de contenido en un archivo 
 Ejemplo de orden en un archivo
```
---- imports
...................
...................
---- decorador
...................
...................
---- clase
    **** declaración de variables
    **** contructor
    **** implementación de interfaces (ngOnInit, ngOnChanges,...)
    **** métodos publicos
    **** métodos privados
```
## Naming
La descripción siempre separada por “-“
## Componentes:

* “descripción”.component.ts
* “descripcion”.component.html
* “descripcion”.component.css

## Módulos:

* “descripción”.module.ts

## Directivas:

* “descripción”.directive.ts

## Pipes:

* “descripción”.pipe.ts

## Routing

* “descripción”-routing.module.ts

## Modelos:
 Las entidades

* “descripción”.model.ts