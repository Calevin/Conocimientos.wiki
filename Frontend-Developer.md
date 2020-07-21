# Frontend Developer

## Conceptos
* WWW: En 1990 Word Wide Web; fue creada por Tim Berners-Lee el cual también creo el consorcio de la W3C

* W3C Word Wide Web Consortium y es el consorcio que estandariza y supervisa las tecnologías del internet HTTP, URL Y HTML

* HTTP (Hyper Text Transfer Potocolo) protocolo de transferencia de hipertexto es la bases que permite la comunicación entre los dispositivos conectados en la red por ejemplo computadores y servidores

* URL (Uniform Resource Locator) el localizador de rescursos uniformes más conocido como la dirección de un sitio web, es la manera que agregamos un punto a la red

* HTML (Hyper Text Markup Language) Es un lenguaje de marcado usado para decirle a tu navegador cómo estructurar la páginas que visitas

* CSS (Cascade style sheets) Es un lenguaje que permite crear páginas web con un diseño agradable para los usuarios

* DOM (Document Object Model) Es una transformación del código HTML escrito por nosotros a objetos entendibles para el navegador.

* CSSOM: así como el DOM para el HTML, EL CSSOM es una representación de objetos de nuestros estilos en CSS.

* Render Tree: es la unión entre el DOM y el CSSOM para renderizar todo el código de nuestra página web.

## HTML
https://htmlreference.io/

## CSS
https://cssreference.io/
### Tips
1. Identifica los diferentes selectores que puedes utilizar para estilizar tu HTML (Universal, Tipo, Clase, ID)
```CSS
//Universal
*{
    margin: 0;
}
//Tipo
h1{
    color: red;
}
//Clase
.saludo {
    font-size: 2em;
}
//ID
#id {
    border-radius: 20px;
}
```
2. Conoce la anatomía de su declaración, es decir, la estructura base con la que debe escribirse
```CSS
//esto es una declaracion:
p {
    color: red;
}
// p     = Selector
// color = Propiedad
// red   = valor
``` 
3. Comprende qué es el modelo de caja y qué propiedades afectan su dimensionamiento
* Margin
* Border
* Padding
* etc

4. Domina cómo se posicionan los elementos. Usando posicionamiento **absoluto, relativo, Flexbox y CSS Grid**

5. Aprende haciendo...


## Redenrizado 
### Proceso de transformación del HTML a DOM
* El codigo se transforma en bytes
* Estos se transforman en caracteres dependiendo de la codificación dada. Esto se encuentra en nuestra etiqueta head.
* Estos caracteres se transforman en tokens, es decir las etiquetas se organizan en tokens. La especificación imperante es la definida por el W3C.
* Los tokens se transforman en nodos, estos objetos son el producto de las etiquetas html.
* Los nodos se colocan en el arbol de renderizado generando el DOM

### Proceso de transformación del CSS a CSSOM
El modelo de objetos CSS (CSSOM) es el conjunto de APIs que nos permite manipular el CSS en Javascript. Así, podemos leer y modificar estilos de forma dinámica.

### Pasos que sigue el navegador para construir las páginas web:
1. Procesa el HTML para construir el DOM.
2. Procesa el CSS para construir el CSSOM.
3. El DOM se une con el CSSOM para crear el [Render Tree](https://developers.google.com/web/fundamentals/performance/critical-rendering-path/render-tree-construction).
4. Se aplican los estilos CSS en el Render Tree.
5. Se “pintan” los nodos en la pantalla para que los usuarios vean el contenido de la página web.

### Anatomía de un Elemento HTML
Nuestros elementos HTML se componen de:
#### Atributos, Anidamiento y Elementos vacíos
* Etiqueta de apertura: el nombre de nuestra etiqueta encerrado entre símbolos de mayor o menor. Por ejemplo: ```</h1>``` .
* Contenido: dentro de nuestras etiquetas podemos añadir texto u otros elementos HTML, lo que conocemos como anidamiento.
* Etiqueta de cierre: son casi iguales que las etiquetas de apertura, pero también necesitan un slash (/) antes del nombre de la etiqueta. Por ejemplo: ```</h1>``` .

Las etiquetas de apertura también pueden tener atributos. Los atributos nos permiten definir características especiales para nuestros elementos: ```<etiqueta atributo=""valor del atributo"">```. Por ejemplo: ```<h1 class=""saludo"">```.

También existen **elementos vacíos**. Estos elementos no tienen contenido ni etiqueta de cierre, solo etiqueta de apertura y atributos. Por ejemplo: ```<img src=""puppy.png"" alt=""mi mascota"">```.

#### !DOCTYPE html, html, head y body
```HTML
<!DOCTYPE html>
```
 Aca se defime que el documento esta bajo el estandar HTML5

```HTML
<html lang="en">
```
Representa la raiz del documento

```HTML
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
```
Aca se encuentran los metadatos (```<meta>```), incluyendo tambien los enlaces (estilos, tipografias, etc)
```HTML
    <title>Documento</title>
</head>
```
El titulo del documento (se muestra en la pestaña)
```HTML
<body>
    <h1>Primer etiqueta</h1>
    <div>
        <p>primer parrafo</p>
    </div>
</body>
``` 
Conedio principal
```HTML
</html>
``` 

#### Elemetos vacios
```HTML
<img>
```
 Se usa para añadir imagenes, atributos:
 * ```src``` se coloca la URL o enlace de la imagen
 * ```alt``` mensaje por si la imagen no carga (tambien por accesesiblidad)
```HTML
<input>
```
 Es campo donde el usuario puede ingresar datos
```HTML
<br>
```
 Salto de linea
```HTML
<hr>
```
 Quiebre temático

### Codigo semántico
 La semántica HTML no es más que darle sentido y estructura a lo que estas escribiendo. Muy importante para el navegador.
  
#### beneficios significativos del HTML semántico son:
* Los motores de búsqueda considerarán tu contenido como palabras clave importantes para influir en los rankings de búsqueda de la página (SEO).
* Los lectores de pantalla pueden usarlo como una señal para ayudar a los usuarios con discapacidad visual a navegar por una página (Accesibilidad).
* Practicidad. El código semántico es más fácil de entender y mantener.
* Reusabilidad. La separación del contenido de la presentación permite que una página sea rediseñada cambiando sólo el CSS.

[HTML: la importancia del código semántico](https://www.4rsoluciones.com/blog/html-la-importancia-del-codigo-semantico-2/)

[Semantic HTML5 Elements Explained](https://www.freecodecamp.org/news/semantic-html5-elements/)

### Tipos de errores en HTML, debugging y servicio de validación de etiquetas

* Errores sintácticos: Son errores de escritura en el código y evitan que el programa funcione. Pueden ser errores de tipado.

* Errores lógicos: En estos la sintaxis es correcta, pero el código no hace lo que debería. El programa funciona, pero de forma incorrecta.

[Depurar el HTML](https://developer.mozilla.org/es/docs/Learn/HTML/Introduccion_a_HTML/Debugging_HTML)

[Servicio de validación de etiquetas - Markup Validation Service](https://validator.w3.org/)

### Anatomía de una declaración CSS
#### Selectores, Propiedades y Valores
Nuestros estilos con CSS se componen de:

* **Selector**: son la referencia a los elementos HTML que queremos estilizar. Los nombres de estas etiquetas van seguidas de una llave de apertura y otra de cierre (```{}```). Por ejemplo: 
```CSS
h1 {}
```
* **Propiedades**: son el tipo de estilo que queremos darle a nuestros elementos. Van seguidas de dos puntos (```:```). Las propiedades deben estar dentro de las llaves del selector que definimos anteriormente. Podemos escribir diferentes propiedades en un mismo selector. Por ejemplo: 
```CSS
h1 { color: }
```
* **Valores**: son el estilo que queremos que tomen nuestros elementos HTML con respecto a una propiedad. Van seguidas de un punto y coma (```;```). Por ejemplo: 
```CSS
h1 { color: red; }
```

#### Tipos de selectores, pseudo-clases y pseudo-elementos
* **Universal (asterisco)**: Es el selector universal. Las propiedades se aplicaran a todos los elementos de nuestro HTML.
```CSS
/* Asterisco (universal) */
* {
  margin: 0;
}
```

* **Tipo**: Son selectores que se aplican a cierto elemento HTML en específico. Las propiedades se aplicaran a la etiqueta que queremos, por ejemplo p, body, html, div, etc.
```CSS
/* Tipo */
h1 {
  color: red;
}
```

* **Clase**: Si nuestras etiqueta de HTML tienen un atributo de class podemos usar ese valor o identificador para que los cambios en el CSS afecten únicamente a ese elemento.
```CSS
/* Clase */
.saludo {
  font-size: 2em;
}
```
* **ID**: Es similar al anterior, si la etiqueta HTML tiene un ID podemos afectar solo ese elemento.
```CSS
/* ID */
#id {
  border-radius: 20px;
}
```

_NOTA: No es recomendable trabajar con selectores de 'tipo' ni de 'ID' dado el exceso de especificidad.
Siempre es recomendable utilizar los selectores de 'clase'_

Las **Pseudo-clases** y **Pseudo-elementos** nos permiten ser aún más específicos con qué elemento o partes de nuestros elementos deben recibir los estilos.
```CSS
/* Pseudo-clases */
p:first-child {
  color: white;
}

p:last-child {
  color: purple;
}

p:nth-child(2n) {
  color: red;
}
/*
::need-more ::before"TAL VEZ" ::after

*/
p::first-letter {
  color: white;
}
```

[Pseudo-elements](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements)

[Pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)

### Modelo de caja, valores relativos y absolutos
Todos los elementos HTML tienen un modelo de caja. Éste se compone, desde dentro hacia fuera: contenido (content), relleno (padding), borde (border), Outline y margen (margin).

_NOTA: Las propiedades de margin se asignan en dirección a las agujas del reloj, en caso de no poner todos los valores:_

```CSS
h1 {
    margin: 10px 20px 30px 40px;
}
/*
top, right, bottom, left
*/
h1 {
    margin: 10px 20px 30px;
}
/*
top, right&left, bottom
*/
h1 {
    margin: 10px 20px;
}
/*
top&bottom, right&left
*/
```
####  Valores relativos y absolutos
* Los valores absolutos son, por ejemplo, centímetros, milímetros, pixeles y pulgadas. Se llaman de esta forma porque no tienen en cuenta a nadie más, no depende de la medida de otra unidad.

* Los valores relativas, llevan este nombre porque depende de otra unidad de medida o elemento. Por ejemplo, porcentajes, vmx, em, entre otros.

### Displays en CSS
 Todos los elementos en CSS son cuadrados o rectángulos y aparte de eso, estos elementos tienen un comportamiento que se define a través de la propiedad display. Los display más comunes y usados son: 

 * **block**: Los elementos se visualizan uno debajo del otro, elementos que por defecto tienen este tipo de display:
 ```HTML
 <div> <p> <h1> <section> <ul>
 ```
 * **inline**: Los elementos se visualizan uno al lado del otro de izquierda a derecha, elementos que por defecto tienen este tipo de display:
 ```HTML
 <span> <em> <b>
 ```
 * **inline-block**: Similar al inline pero respeta el width y el height que se le asigne a los elementos

* **none**: Este display es utilizado para ocultar elementos si eliminarlos por completo del DOM

* **table**: Los elementos con este display se comportan como los elementos ```<table>```

* **flex**: [Ver: A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

* **grid**: [Ver: A Complete Guide to Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)

### Funciones de las propiedades CSS más usadas
#### width: 
Define el ancho de un elemento. Por ejemplo: ```width: 20px;```.

#### height: 
Define el alto de un elemento. Por ejemplo: ```height: 20px;```.

#### background: 
Puede definir el color de fondo o la url de fondo de un elemento. Por ejemplo: background: ```url(';puppy.png';);```.

#### background-color: 
Define el color de fondo de un elemento. Por ejemplo: ```background-color: red;```.

#### color:
 Define el color de nuestros textos. Estos colores los podemos escribir de 3 formas en CSS:

* Con los nombres de los colores. Por ejemplo: ```black, red, green```.
* Sistema hexadecimal: Donde blanco se define como ```#FFFFFF``` y negro como ```#000000```. Una página que me gusta mucho para sacar colores en hexadecimal es colorhunt.co.
* RGB: Donde la R significa Red, G significa Green y B significa Blue; por lo que escribimos rgb(red, green, blue) y cada uno de ellos es un valor de 0 a 255 que describe la intensidad de ese color. Por ejemplo, para denotar el color verde, escribimos: ```rgb(0, 255, 0)```. También a estos valores se les puede agregar una opacidad (transparencia) que va de 0 a 1, por ejemplo: ```rgba(0, 255, 0, 0.5)``` lo que quiere decir que el color verde lo queremos con una transparencia del 50%.

#### border:
 Define el tamaño, estilo y color del borde de un elemento. Por ejemplo: ```border: 2px solid yellow;```.

#### border-radius: 
Define qué tan redondeado quiero mi elemento. Por ejemplo: ```border-radius: 20px;```.

#### margin:
Define la margen de un elemento. Por ejemplo: ```margin: 2px``` (lo que quiere decir que mi elemento tendrá márgenes en todos sus lados de 2px).

Si quiero que mi elemento tenga margen superior de 2px, margen inferior de 4px, margen derecha de 3px y margen izquierda de 5px, lo escribiría de la siguiente forma: ```margin: 2px 3px 4px 5px```. El primer valor es la margen superior y siempre va en sentido de las manecillas del reloj.

* ```margin-right: 10px;```: margen a la derecha de 10px
* ```margin-top: 10px;```: para la margen superior
* ```margin-bottom: 10px;```: para la margen inferior
* ```margin-left: 10px;```: para la margen izquierda.


#### padding:
Define la distancia del borde de un elemento hasta su contenido. Por ejemplo: ```padding: 2px``` (lo que quiere decir que mi elemento tendrá un “margen interno” en todos sus lados de 2px).

Si quiero que mi elemento tenga padding superior de 2px, padding inferior de 4px, padding a la derecha de 3px y un padding a la izquierda de 5px, lo escribiría de la siguiente forma: ```padding: 2px 3px 4px 5px```. El primer valor es la padding superior y siempre va en sentido de las manecillas del reloj al igual que con las márgenes.

* ```padding-right: 10px```: padding a la derecha de 10px
* ```padding-top: 10px;```: para la margen superior
* ```padding-bottom: 10px;```: para la margen inferior
* ```padding-left: 10px;```: para la margen izquierda

#### font-size: 
Define el tamaño de la fuente. Por ejemplo: ```font-size: 20px;.```

#### font-family: 
Define la familia tipográfica de la fuente. Por ejemplo: ```font-family: 'Roboto', sans-serif;```.

[Una página de fuentes](fonts.google.com)

#### opacity: 
Determina la transparencia del elemento. Tiene valores entre 0 y 1, que pueden verse como un porcentaje. Por ejemplo, si quiero que mi elemento se vea con una transparencia del 50%, escribiría: ```opacity: 0.5;```.

#### outline: 
Un término algo desconocido es el esquema de los elementos HTML. Un esquema es una línea (por defecto, de color azúl) que se dibuja alrededor de los elementos que hace que “se destaquen”.

Lo anterior sucede mucho en elementos como los ```<input>s``` y los ```<button>s```. Si no queremos ver esa línea, lo que hacemos es ```outline: none;```. Aunque también podemos decirle que tenga determinado estilo, color, tamaño, entre otras. Por ejemplo:
```CSS
outline-style: solid;
outline-color: red;
outline-width: 5px;
```

#### box-sizing: 
Cuando trabajamos con paddings, por ejemplo, veremos que el tamaño de nuestro elemento crece. Es decir, si tengo:
```CSS
div {
   background: pink;
   width: 20px;
   height: 20px;
}
```
Y luego le agrego un padding de 20px, veré en el navegador que mi div ya no tiene un ancho y un alto de 20px, sino de 40px cada uno. Lo que quiere decir que el padding hizo que creciera mi elemento. Sin embargo, si yo no quiero que el padding afecte los 20px originales, le agrego la propiedad ```box-sizing``` para que el tamaño total del elemento incluya el padding también y no se vea afectado por él.

#### transition: 
Las transiciones CSS le permiten cambiar los valores de las propiedades sin problemas durante una duración determinada. Debemos tener presente que una transición NO es una animación. Una transición va de un punto A a un punto B sin interrupciones o saltos en medio.

[Using CSS transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Transitions/Using_CSS_transitions)

[transition](https://css-tricks.com/almanac/properties/t/transition/)

#### animation: 
Esta propiedad permite que animemos nuestros elementos.

[Using CSS animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations/Using_CSS_animations)

[animation](https://css-tricks.com/almanac/properties/a/animation/)

### Posicionamiento en CSS
En CSS los elementos se posicionan utilizando las propiedades top (superior), bottom (inferior), left (izquierda) y right (derecha), pero sólo funcionarán si la propiedad position está establecida. Esto quiere decir que si quiero que mi elemento div esté completamente a la derecha, debo escribir en mi CSS lo siguiente:
```CSS
div { position: absolute: right: 0px; }
```
La propiedad position tiene 7 valores diferentes: 

* relative: El elemento se coloca en relacion a su posicion normal.
* absolute: Los elementos se ubican en relacion al elemento relativo mas cercano. Se puede hacer uso de las propiedades top, bottom, left, right
* fixed: El elemento se ubica en relacion con la ventana del navegador y tambien se ve afectado por las propiedades top, bottom, left, right
* sticky: El elemento se posiciona en funcion de la posicion de desplazamiento del usuario, si se ubica a la izquierda siempre va a estar ahi sin importar cuantas veces haga scroll de la pagina
* static: Los elementos HTML son estaticos por defecto, siguen el flujo normal de la pagina y no se ven afectados por las propiedades: top, bottom, left, right
* initial: Ubica el elemento en la posicion que tiene de forma prederminada
* inherit: Hereda esta propiedad de su elemento padre.

### ¿Qué son y para qué nos sirven las arquitecturas CSS?

Los objetivos son:

* Predecible: Escribir reglas claras.
* Reutilizable: No escribir codigo redundante.
* Mantenible: Que sea facil de leer y adaptarnos a los estandares.
* Escalable: Que pueda crecer facilmente pero sin afectar el rendimiento.

Buenas practicas

* Establecer reglas para que el equipo se entienda.
* Explicar la estructura base o dar los fundamentos del proyecto a un nuevo integrante.
* Evitar hojas de estilo muy extensas
* Tener una buena documentación explicando ciertos aspectos del codigo.

#### OOCSS
 css orientado a objetos. Separa el diseño del contenido, así podemos reutilizar nuestro código
```CSS
// ejemplo, en vez de para cada elemento una clase.
.globalWidth {
	width: 100%;
}
```
[An Introduction To Object Oriented CSS (OOCSS)](https://www.smashingmagazine.com/2011/12/an-introduction-to-object-oriented-css-oocss/)

#### BEM
Block Element Modifier. Separa los bloques, elementos y los modificadores
```CSS
.header {}  // bloque
.header__button--red {} // block, element, modifier
```
[Get BEM Introduction](http://getbem.com/introduction/)

#### SMACSS
Scalable and Modular Arquitecture for CSS. Arquitectura de css escalable y modular. Para eso se realizan cinco pasos

1. Dividir nuestro css en componentes **base**
2. Definir **Layout**: Elementos que se utilizan solo una vez. ej. Footer, Header
3. Definir **Modulos**: Componentes que se usan mas de una vez
4. Definir **Estados**: Estos estados definen los cambios que existen en nuestros elementos/componentes. ej. Cambio de color cuando hacen hover
5. Definir **Temas**: Separar los temas y sus cambios. Si tuvieras temas

[A flexible guide](http://smacss.com/)

#### ITCSS
Inverted Triangle CSS. Triangulo Invertido de CSS. Lo que nos indica esta metodologia es poder dividir todos nuestros archivos de css en ciertas partes para que no se mezclen.
* Ajustes
* Herramientas
* Genérico
* Elementos
* Objetos
* Componentes
* Utilidades

Se busca evitar la especificidad.

_NOTA: Especificidad: Hay elementos que tienen mucho mayor pesos que otros_
_NOTA 2: No es tan buena practica usar !important_

[How do I make my CSS scalable and maintainable?](https://www.xfive.co/blog/itcss-scalable-maintainable-css-architecture/)

#### Atomic Design
Basados en la quimica.

Atomos < Moleculas < Organismos < Templates < Paginas

[atomic design](https://bradfrost.com/blog/post/atomic-web-design/)

_La eleccion de la metodologia depende del proyecto y del equipo_

### ¿Qué es un componente?
Un componente, tanto en diseño como desarrollo web, es un elemento muy pequeño que tiene la capacidad de ser reutilizado en diferentes partes de una aplicación. Por ejemplo: botones, iconos, cards, entre otras.

#### Selector ~
El selector ~ de CSS nos permite dar estilos a todos que cumplan los requisitos y sean “hermanos directos”, es decir, que tengan el mismo elemento padre.
Por ejemplo:
```CSS
.PrimerTitulo ~ h2 {
  background-color: red;
}
```
```html
<article class="ContenedorPadre">
  <h2 class="PrimerTitulo">Este es el primer elemento H2</h2>
  <!-- Este título tendrá color de fondo rojo -->
  <h2>Este es el segundo elemento H2</h2>
  <div class="ElementoPadreDiferente">
      <!-- Este título NO tendrá color de fondo rojo porque su padre es diferente -->
    <h2>Este es el tercer elemento H2</h2>
  </div>
  <!-- Este título también tendrá color de fondo rojo -->
  <h2>Este es el cuarto elemento H2</h2>
</article>
```

#### Selector +
También existe el selector +. Solo aplica los estilos al primer hermano directo de nuestros elementos.
```CSS
.PrimerTitulo + h2 {
  background-color: blue;
}
```
```html
<article class="ContenedorPadre">
  <h2 class="PrimerTitulo">Este es el primer elemento H2</h2>
  <!-- Este título SÍ tendrá color de fondo azul -->
  <h2>Este es el segundo elemento H2</h2>
  <div class="ElementoPadreDiferente">
      <!-- Este título NO tendrá color de fondo azul -->
    <h2>Este es el tercer elemento H2</h2>
  </div>
  <!-- Este título no tendrá color de fondo azul -->
  <h2>Este es el cuarto elemento H2</h2>
</article>
```

### Flexbox
Uno de los trabajos más difíciles en CSS es alinear elementos. Para hacerlo más fácil podemos contar con Flexbox.

Es importante tener presente que tendremos un contenedor y los elementos que queremos organizar dependiendo de nuestras necesidades.

[FLEXBOX FROGGY](https://flexboxfroggy.com/#es)

[A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

[Conceptos Básicos de flexbox](https://developer.mozilla.org/es/docs/Web/CSS/CSS_Flexible_Box_Layout/Conceptos_Basicos_de_Flexbox)

[flexbox cheatsheet](https://darekkay.com/dev/flexbox-cheatsheet.html)

[CSS Flexbox Simulator](https://juliansci.github.io/css-flexbox-simulator/)

### CSS Grid
Con CSS Grid podemos maquetar todo el layout/estructura general de nuestro sitio para que se adapten a diferentes tamaños de pantalla, lo que conocemos como diseño responsivo.

Al igual que Flebox, tenemos propiedades diferentes, tanto para el contenedor como para los elementos, y podemos usarlos dependiendo de nuestras necesidades.

[GRID GARDEN](https://cssgridgarden.com/#es)

[Web Design Experiments by Jen Simmons](https://labs.jensimmons.com/)

[Curso de CSS Grid Layout](https://platzi.com/clases/css-grid-layout/)

[A Complete Guide to Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)

[grid Mozilla](https://developer.mozilla.org/es/docs/Web/CSS/grid)

### Media queries
Los media queries nos ayudan a ajustar nuestros diseño a dispositivos más pequeños como tablets y celulares.

Es recomendable seguir la metodología de Mobile First: comenzar a diseñar para el dispositivo más pequeño e ir creando las media queries para las pantallas más grandes.

### Preprocesador
Una de las cosas que puedes hacer para evitar tantas líneas de código es utilizar los preprocesadores de CSS, los cuales extienden las funcionalidades de CSS común, permitiéndonos tener variables, funciones, mixins, reutilización de código, flexibilidad en el desarrollo, etc.

#### ¿cómo es que funcionan los preprocesadores?
Un preprocesador se escribe con una sintaxis especial que nosotros le indicamos y debe compilarse a CSS para ser comprendido por el navegador. En sí lo que estamos haciendo es CSS pero con esteroides.

Los más conocidos y usados son: [LESS](http://lesscss.org/), [SASS](https://sass-lang.com/guide) y [Stylus](http://lesscss.org/)

[Curso de Preprocesadores CSS](https://platzi.com/clases/preprocesadores/)

### SAAS
[Taller de SASS & BEM](https://github.com/teffcode/sass-workshop#1-introducci%C3%B3n-a-sass-syntactically-awesome-stylesheets)

[Video: Compila SASS Automaticamente en Visual Studio Code](https://www.youtube.com/watch?v=A1tyKkkziTc)

#### Variable
Definimos la variable con $nombreDeVariable:
```CSS
$blanco : #fff;
```
para usarlo
```CSS
a {
	color: $blanco
}
```
#### ANIDAMIENTO
Para usar una regla de estilos dentro de otra:
```CSS
.login__container—register {
  font-size: 14px;
	  a {
		  color: $blanco;
		  font-weight: bold;
		  text-decoration: none;
	  }
}
```
En vez de como las teníamos antes:
```CSS
.login__container—register {
font-size: 14px;
 }
.login__container—register a {
	color: $blanco;
	font-weight: bold;
	text-decoration: none;
}
```
#### HERENCIA EN SASS:
Definimos una regla de estilos:
```CSS
.flex {
  display: flex;
  align-items: center;
}
```
Y para heredarla a otra regla o elementos:
```CSS
.header {
  @extend .flex
  background-color: #000;
  heigth: 100px;
  width: 100%;
}
```
#### MIXINS
Se define el mixing con: @mixin nombre (sin punto precediendo el nombre)
```CSS
@mixin flex {
  display: flex;
  align-items: center;
}
```
Para aplicarlo: donde se quiera incluir se pone @include nombre;
```CSS
.header {
@include flex;
  background-color: #000;
  heigth: 100px;
  width: 100%;
}
```

### Accesibilidad 
Debemos pensar en esas personas con una discapacidad visual que no tienen la posibilidad de ver lo mismo que la mayoría de nosotros. Estas personas no siempre usan el mouse, sino lectores de pantalla.

Un Lector de Pantalla se encarga de leer toda la aplicación elemento por elemento. Que los lectores de pantalla funcionen es responsabilidad de las y los desarrolladores: debemos tener muy buena semántica, usar las etiquetas y atributos adecuados entre otras.

[Curso de Accesibilidad Web](https://platzi.com/clases/accesibilidad-web/)

[ANDI (Accessible Name & Description Inspector) is a free tool to test web content for accessibility.](https://www.ssa.gov/accessibility/andi/help/install.html)

[tabindex Mozilla](https://developer.mozilla.org/es/docs/Web/HTML/Atributos_Globales/tabindex)

### Links
[Firefox Browser Developer Edition](https://www.mozilla.org/es-MX/firefox/developer/)

[calc Mozilla](https://developer.mozilla.org/es/docs/Web/CSS/calc)

[Apuntes de un compañero](https://docs.google.com/document/d/187I3KCPVncnD00_7xJ9smhSPXPNMOYPwjavWakPycCM/edit#heading=h.aw8v9w97b68o)