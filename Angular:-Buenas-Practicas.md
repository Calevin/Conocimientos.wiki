https://github.com/OpenWebinarsNet/Angular-buenas-practicas
## Estructuras de carpetas
Cuatro principales carpetas para estructurar nuestro código:
```
// VISTAS DEL PROYECTO
// POR EJEMPLO UNA APP CON 2 LAYOUTS/MODULOS DISTINTOS:
....components

//EJEMPLO 1: LOGIN
    ....login

        ....components

            ....login-card
                ....login-card.component.css
                ....login-card.component.html
                ....login-card.component.ts

            ....login-routing.module.ts
            ....login.module.ts

        ....layout
            ....container
                ....login-container.component.css
                ....login-container.component.html
                ....login-container.component.ts
        ....login-layout.module.ts

//EJEMPLO 1: WEATHER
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

// SERVICIO EJEMPLO
    ....weather-service
// MODELO DE DICHO SERVICIO
// NO SE VAN A USAR EN OTRO LUGAR 
//LA LOGICA ESTARIA EN EL BACK
        ....models
            ....forecast.model.ts
            ....weather.model.ts
        ....weather-service.module.ts


// CONTROLES GENERICOS (SE PODRIAN LLEVAR A OTRA APP SIN PROBLEMAS)
....ui-controls
// DIALOGOS
    ....dialogs

// DIRECTIVAS
    ....directives
        ....menu-dropdown
        ....dropdown.directive.ts
        ....dropdowntoggle.directive.ts
    ....directives.module.ts

// CONTROLES DE FORMULARIO
    ....form-controls

// COSAS DE MATERIAL
    ....material

// PIPES RE-UTILIZABLES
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