* Flex es un plugin de composer. 
* Cuando se instala un bundle flex "intercepta" la instalación. 

Los bundles tienen un fichero de configuración denominado "recipe" (receta) que contiene todo lo necesario para poder integrar el bundle con la app, esta receta puede crear ficheros en nuestro proyecto, o simplemente definir nuevas variables de configuración en el fichero .env, por ejemplo el bundle utilizado por doctrine creará una variable de entorno en el fichero .env

## Links:
https://webtech.cubava.cu/2018/01/15/symfony-flex-al-detalle/