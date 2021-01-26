## Creacion
Si vamos a eclipse en "window", "preferences", "java", "editor", "templates" y pulsamos "new" sale una ventana en la que podemos poner

* En el campo "name" ponemos por ejemplo "getLog".
* Contexto: java
* Dejar marcado "automatically inserted"
* En "description" poner descripción
* En el campo de **Pattern** poner la línea de código: el comentario, etc. Al llegar al nombre de la clase, pulsar el botón "insert variable" y elegir "enclosing_type". Eso agregara un ${enclosing_type}.
* Guardar

 Ahora en el editor escribimos "getLog" y pulsamos Ctrl-espacio y automáticamente se inserta toda la línea de código, poniéndose automáticamente el nombre de la clase correcta.

### Links:
http://chuwiki.chuidiang.org/index.php?title=Nuestros_propios_autocompletar_en_eclipse