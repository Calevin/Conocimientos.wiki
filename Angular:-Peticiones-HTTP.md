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
export class AppModule {
  getDatos(): Observable<Dato>{
    return this.http.get<Dato>('/api/endpoint');
  }
}
```

### Links
https://angular.io/api/common/http/HttpClient