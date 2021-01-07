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
      multi: true
   }
 ],
```

