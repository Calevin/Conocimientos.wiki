```
ng generate service nombreServicio 
```

 Se utilizan para añadir funcionalidad que necesita nuestra aplicación.

 Aumentan la posible reutilización de funcionalidades entre componentes.

Usos más habituales:
* Reutilización de código
* Peticiones a REST API 

# Formas de añadir un servicio al Inyector 

## Niveles del Inyector
```
Inyector raíz
    Inyector de un sub-módulo
        Inyector de un componente
```

## Inyector raíz
1.- Por defecto cuando se crea un servicio
```js
@Injectable({
    providedIn: 'root'
})
```

2.- Añadiendo el servicio a los providers del módulo raíz
* Módulo raíz. Acceso de toda la aplicación.
* Sub-módulo. Acceso solo a nivel de este sub-módulo. 

```js
@NgModule({
    ...
    providers: [nuevoServicio]
    bootstrap: [AppComponent]
})
export class AppModule { }
```

## Inyector de un sub-módulo
Añadiremos el servicio a los providers del sub-módulo
```js
@NgModule({
    ...
    providers: [nuevoServicio]
})
export class subModule { }
```
## Inyector de un componente
Añadiremos el servicio a los providers del componente

* Solo se podrá usar en este componente.
* Por cada instancia del componente, se creará otra de este servicio 

```js
@Component({
    ...
    providers: [nuevoServicio]
})
```

# Ejemplo
```typescript
import {Injectable} from '@angular/core';
import {HttpClient} from '@angular/common/http';

@Injectable({
    providedIn: 'root'
})
export class HttpService {

    constructor(private httpClient: HttpClient) { }
}
```
