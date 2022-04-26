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

### meta
* ```<meta charset="utf-8">``` Es lo que pondremos siempre para no tener problemas con caracteres “extraños” (acentos, ñ etc…) u otros tipos de alfabetos.
* ```<meta name="description" content="......">``` Es lo que incluiremos para añadir una descripción sobre lo que es mi web. Ese texto descriptivo irá en en el atributo content.
* ```<meta name="keywords" content="...">``` Es lo que incluiremos para categorizar el contenidos de mi web. Por ejemplo: content="programacion,html,meta"
* ```<meta name="author" content="yo">```
* ```<meta name="viewport" content="width=device-width, initial-scale=1.0">``` que es nuevo en HTML5 y que me asegura que mi web escalará para adaptarse a la pantalla del dispositivo. Esto, no obstante no asegura que se vea bien.
* ```<meta http-equiv="refresh" content="X">``` que refrescará la web cada X segundos. Puede ser interesante para mostrar actualizaciones automáticamente en páginas que cambian , por ejemplo, las de resultados deportivos.

