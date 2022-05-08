## Definicion
son dos nuevos valores (HTML5) que vamos a poder dar a la propiedad CSS display y que nos van a permitir, junto con otras propiedades, maquetar nuestras páginas web de una manera más fácil a la que se usaba tradicionalmente….

## Flex
La idea principal de la maquetación con elementos FLEX es que vamos a tener un elemento (una etiqueta) que va a poder controlar propiedades de
los elementos que contiene.

Elementos que lo conforman:
* El contenedor FLEX ```display:flex```
* Los elementos flexibles que están dentro y cuyas propiedades modificaremos

### PROPIEDADES MODIFICABLES (de los elementos flexibles):
Es decir propiedades que usamos para maquetar y de una forma más fácil a la forma tradicional. 

* La altura
* La anchura
* El orden
* La alineación vertical
* La alineación horizontal
* La distribución a lo largo del contenedor

### Ejemplo:
El primer paso para maquetar usando elementos FLEX es añadir la propiedad FLEX al contenedor. 
```css
.container {
  display:flex;
  flex-direction: row-reverse;
}
```
```html
<div class="container">
  <header>
    <div><p>Primera frase</p></div>
    <div><p>Segunda frase</p></div>
    <div><p>Tercera frase</p></div>
  </header>
</div>
```

## Grid
Elemento contenedor con ```display:grid```
* Es el sistema para maquetación más potente
* Permite trabajar con filas y columnas (no una sóla dimensión)

