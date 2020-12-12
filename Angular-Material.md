# Angular Material
## Instalacion
```
npm install --save @angular/material @angular/cdk
```
Animaciones
```
npm install --save  @angular/animations
```
 Soporte de gestos tactiles
```
npm install --save hammerjs

//requiere ser importando en el main.ts
// import 'hammerjs';
```

 En app-module.ts
```
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
//... se agrega de manera global
  imports: [
    BrowserAnimationsModule
```