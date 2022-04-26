## Atributos
Características
* Proporcionan información adicional sobre la etiqueta
* Todas las etiquetas "pueden" tener atributos (uno o varios)
* Siempre en la "apertura"
* Los hay generales y los hay específicos
* Se representan mediante clave="valor" ```id="container"```

## Buenas practicas
* Tanto las etiquetas y atributos deben ir en minúsculas
* Cierra todos los elementos con contenidos
* Pon comillas "..." al valor de los atributos
* Cierra las etiquetas sin contenido (hay quien opina diferente)
* Tabular

## Árbol DOM
La estructura de una página Web tiene forma de árbol con un único nodo raíz
```html
<html>
<head>
  <title>TITULO PAGINA</title>
</head>
<body>
  <h1>HOLA MUNDO</h1>
</body>
```

## Head
* No representa contenido alguno
* Contiene metadata que son elementos que describen la información de la página
* Contiene enlaces a hojas de estilos y scripts usados por nuestra página.

### Etiquetas destacadas:
* title: nos sirve para indicar el título de la página que es lo que se muestra en la parte de arriba del navegador.
* style: permite incluir estilos.
* meta: nos va a servir para dar una descripción de la página de diversas formas y maneras.
* link: para enlazar con archivos externos, normalmente hojas de estilos.
* base: para indicar la ruta base para contruir el resto de las rutas a archivos en mi página web.
* script: para incluir normalmente archivos javascript.



