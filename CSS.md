## Maneras de añadirlos
De manera general podremos añadir CSS a nuestro HTML de cuatro formas:

### Estilos In-line
Es una atributo general que está presente en todas aquellas etiquetas que sirven para describir el contenido de la página.
```html
    <h1 style="color:red">
    ...
    <h1>
```

### Etiqueta Style
La etiqueta <style> me permite definir todos los estilos de una misma página web en un único sitio que, normalmente, suele estar en la cabecera.


```html
    <style>
     h2 {
         color: green;
     }
    </style>
```

### Directiva @import
Nos permite importar un fichero css directamente en nuestro HTML.

Se utiliza dentro de la etiqueta style de esta manera:

```html
    <style>
        @import 'css/import.css';
    </style>
```
_import.css sería el nombre de nuestro fichero de estilos puediendo ser el que nosotros queramos._

Utilizar esta técnica me permite realizar cambios en el estilo de toda mi web únicamente tocando un fichero.

Sin embargo hay un inconveniente. El rendimiento, ya que es bloqueante en algunos navegadores, y se para la descarga del resto de la página hasta que no se ha descargado la hoja de estilos.

Por lo tanto hay que usar esta opción con cuidado.

### Etiqueta link
**Opcion recomendada:** Tendremos un único punto de cambio y a la vez no es bloqueante.

Un ejemplo de uso de esta etiqueta, que se pone dentro de la cabecera, es:
```html
    <link href="css/estilos.css" rel="stylesheet" type="text/css" />
```
Tiene tres atributos en los que indicamos qué fichero quiero (href), que tipo de fichero es (type) y relación que existe entre el documento y el documento enlazado (rel)

