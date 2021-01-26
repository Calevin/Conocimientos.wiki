 Un Snippet no es más que un trozo de código pequeño que puede servir como ejemplo de cómo se usa alguna determinada función o clase, para poder hacer copy-paste de él, etc.

Eclipse nos permite tener una lista de snippets...

## Guardar un snippet

Para decirle a eclipse que nos guarde este trozo de código como un snippet, símplemente lo seleccionamos, damos al botón derecho del ratón para sacar el menú y elegimos la opción "Add to Snippet...". Se abre una ventana preguntando por el nombre de la categoría. Ponemos un nombre cualquiera, "Swing", por seguir con el ejemplo mencionado. Entonces se abre una ventana como la siguiente:

* En "Name" ponemos un nombre que nos facilite acordarnos de qué tiene el snippet, por ejemplo "visualizar frame"
* En "Description" ponemos un texto más largo describiendo qué hace el snippet, por ejemplo, "da tamaño, centra y visualiza frame"
* Es normal que este trozo de código no nos valga tal cual. Posiblemente, de un sitio a otro, la variable que contiene el JFrame no sea "elJFrame". En otro sitio puede ser "laVentana" o "miAplicacion". Lo que hacemos entonces, pulsando el botón "new" que tenemos en el lado derecho de la tabla, es crear una nueva variable. A esa variable, la llamamos por ejemplo "frame".
* En el trozo de código, cambiamos todos los "elJFrame" por "${frame}". De esta manera, cuando vayamos a usar el snippet (el "paste") en otro sitio de código, eclipse nos preguntará qué queremos poner en lugar de ${frame}.

## Usar el snippet
Para usar el snippet, sólo tenemos que abrir la ventana de snippets. Lo más cómodo es tenerla como pestaña en alguna parte de nuestro eclipse. Para ello, "window" -> "show view" -> "others..." y en la ventana que sale elegimos "general" -> "snippets". Esto nos mostrará la vista como pestaña según se ve en la siguiente imagen