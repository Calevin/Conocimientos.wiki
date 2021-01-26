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

## Uso Manual 
### Agregar un tema
 En styles.css
```css
@import "@angular/material/prebuilt-themes/indigo-pink.css";
```

### Agregar iconos y fuente
 en index.html
```html
<head>
    <link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Roboto:300,400,500,700&display=swap" />
    <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons" />
```

### Usar componente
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

## Uso integrado al angular cli
```
ng add @angular/material
--elegir tema
--elegir soporte a hammerjs
--elegir animationes
```
### Generar componente
 Un dashboard
```
ng generate @angular/material:dashboard tablero
```
 Una tabla
```
ng generate @angular/material:table tabla
```

## Uso de modulo especifo para imports de angular
```
ng generate module material
```
 mover modulos al nuevo modulo: material.module.ts
```typescript
import { MatButtonModule } from '@angular/material/button';
//...
  imports: [
    MatButtonModule
  ],
  exports: [
    MatButtonModule,
```

## Layout
 Para organizar componentes
### Taps
 Son pestañas, son vistas separadas, una sola es visible a la vez
```html
<mat-tab-group>
    <mat-tab label="Primero">Primero</mat-tab>
    <mat-tab label="Segundo">Segundo</mat-tab>
    <mat-tab label="Tercero">Tercero</mat-tab>
</mat-tab-group>
```

### Cards
 Contenedores estilizados
* Titulo: mat-card-title
* Subtitulo: mat-card-subtitle
* Imagen
* Contenido
* Acciones

```
```

### Links
[Getting Started with Angular Material](https://material.angular.io/guide/getting-started)