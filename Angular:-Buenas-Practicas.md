https://github.com/OpenWebinarsNet/Angular-buenas-practicas
## Estructuras de carpetas
Cuatro principales carpetas para estructurar nuestro código (dentro de la carpeta app):
* **/components:** Tiene una carpeta por cada modulo/grupo/layout, ejemplo login, weather, cada carpeta tiene una carpeta layout y otra carpeta components
* **/core:** Funcionalidades que se pueden compartir **con otras apps**, ejemplo auth, cache, funciones core, localization, etc
* **/services:** Si lo servicios estan en un modulo pueden inyectarse/usarse en toda la app
* **/ui-controls:** Controles que se puede compartir **con otras apps**, ejemplo modulo material, pipes, directivas, form-controls, dialogos, ui-button, ui-icons, ui-input 

```
// VISTAS DEL PROYECTO
// POR EJEMPLO UNA APP CON 2 LAYOUTS/MODULOS DISTINTOS:
....components

//EJEMPLO MODULO: LOGIN
    ....login

        ....components

            ....login-card
                ....login-card.component.css/.html/.ts

            ....login-routing.module.ts
            ....login.module.ts

        ....layout
            ....container
                ....login-container.component.css/.html/.ts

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