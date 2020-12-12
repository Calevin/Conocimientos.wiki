# Angular Material
## Instalación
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
```typescript
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
//... se agrega de manera global
  imports: [
    BrowserAnimationsModule
```

## Agregar un tema
 En styles.css
```css
@import "@angular/material/prebuilt-themes/indigo-pink.css";
```

## Agregar iconos
 en index.html
```html
<head>
    <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons" />
```

## Usar componente
1) importarlo en el app-module
```typescript
import { MatButtonModule } from '@angular/material/button';
//...
  imports: [
    MatButtonModule
```
2) usarlo
```html
<button mat-raised-button color="primary">Primario</button>
```