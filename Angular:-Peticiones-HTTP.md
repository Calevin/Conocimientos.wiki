# Peticiones HTTP en Angular
## Clientes
 Angular provee un cliente simplificado **HttpClient (@angular/common/http)**
```typescript
import { HttpClientModule } from "@angular/common/http";

@NgModule({
  imports: [
    BrowserModule,
    HttpClientModule
  ],
  providers: [],
  bootstrap: [AppComponent]

})
export class DatoService {
  getDatos(): Observable<Dato>{
    return this.http.get<Dato>('/api/endpoint')
        .pipe(
          catchError(this.manejarError)
        );
  }

  private manejarError(error: HttpErrorResponse){
    if(error.error instanceof ErrorEvent){
      //Error del lado del cliente
      console.error('Error: ', error.error.menssage);
    } else {
      //Error en el servidor
      console.error(`Backend error ${error.status} ${error.error}`);
    }
    //Retorna un Error como observable
    return throwError('Error inesperado');
  }
}
```
 Componente:
```typescript
mostrarDatos() {
  this.datoService.getDatos()
    .pipe(
      // Para debuggear
      tap(cursos => console.log('algo util') ),
      // catchError from rxjs/operators
      // catch and remplace
      catchError(error => {
        this.mensajeError = error;
        // se puede reemplazar el flujo por un array vacio: return of([]);
        // Mejor se puede retornar un observable vacio propio de rxjs
        return EMPTY;
      })
    ).subscribe(
      (respuesta: Dato) => this.datos = respuesta
    );
}
```


### Links
https://angular.io/api/common/http/HttpClient