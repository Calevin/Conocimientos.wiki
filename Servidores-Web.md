# Arquitecturas
## Clasica (Cliente/Servidor)
Un cliente (Navegador, Webview) solicita un documento a un servidor . El servidor lo procesa y devuelve un documento al cliente.

*Implica:*
* Recarga de página por cada petición
* Renderizado del documento en el servidor. El servidor entrega el documento con todo el HTML. Es por esto por lo que las “arañas” de los motores de búsqueda, pueden indexar contenido.
* Puede haber o no sesión.

## RIA (Rich Internet Application)
Son aplicaciones de Escritorio ejecutadas en el contexto de un navegador. Según la información que se consulte puede resultar que una RIA es lo mismo que una SPA. De hecho comparten muchos conceptos.

El concepto básico para diferenciarlo de una arquitectura clásica es el uso AJAX para evitar recargas de página, y el aumento de protagonismo de Javascript y CSS para pasar de un documento de presentación a una interfaz más interactiva.

Podemos distinguir tres tipos de RIA:

* Basada en navegador : uso de AJAX y tecnologías sólo web (HTML, Javascript y CSS)
* Basada en un complemento : se apoyan en tecnologías como Flash o SilverLight
* Basadas en cliente : como Adobe Air o JavaFX

*Implica:*
* Uso extensivo de AJAX
* El estado de la Aplicación se maneja en el cliente y muta en función de peticiones ajax al servidor. El cliente es el encargado de actualizar el estado en la interfaz en base a la respuesta que reciba del servidor.

## SPA (Single Page Application)
La idea fundamental por la que surgieron las SPA’s fue algo ya basado en las RIA’s, que es el concepto de evolucionar el estado de una aplicación en base sólo a los datos del servidor y no a la vista renderizada del servidor ( marcado + datos injectados). Mover solo los datos por la red es mas barato y mas rápido

Una diferencia con respecto a las RIA’s es que la barra de direcciones se modifica acorde al estado empleando la History API de HTML5, dando la sensación al usuario de estar navegando pero con la ventaja de evitar recargas de página).

*Implica:*
* Manejo del Histórico de navegación en el cliente
* Presenta un problema para el SEO, ya que ya no se renderizan todas las páginas en el servidor, sólo la primera.




