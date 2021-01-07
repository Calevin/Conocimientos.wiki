 En el app.module.ts
```
 ],
 providers: [
   {
      provide: HTTP_INTERCEPTORS,
      useClass: MiInterceptor,
      multi: true
   }
 ],
```

 El interceptor (es un servicio)
