## Creación (es un servicio)
```
ng g s interceptores/mi-interceptor
```

## Código del interceptor 

 El servicio debe implementar HttpInterceptor e implementar el método intercept


```typescript
@Injectable({ providedIn: 'root'})
export class MiInterceptor implements HttpInterceptor {
  
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
        console.log('Paso por el interceptor');

        const headers = new HttpHeaders({
          'token-usuario': 'ABCDEFGHIJK'
        });

        const reqClone = req.clone({
          headers
        });

        return next.handle( reqClone )
          .pipe(
            catchError (this.manejarError ) // catchError es un operatros de RxJs
          );
  }

  manejarError ( error: HttpErrorResponse ) {
    console.log( 'ERROR');
    return throwError( 'Error personalizado' );
  }
}
```

## Configuración 
 En el app.module.ts
```typescript
 ],
 providers: [
   {
      provide: HTTP_INTERCEPTORS,
      useClass: MiInterceptor,
      multi: true //para que este pendiente de todas las peticiones
   }
 ],
```

