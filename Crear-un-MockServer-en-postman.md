by JESCOB26 
# Pre requisitos:
* Ninguno

# Situación:
Quiero un MockServer que me retorne datos para poder testear las peticiones Http que creo en mi aplicación angular. Para el ejemplo vamos a crear un mockServer que retorne una lista de notas de crédito para usarlo en las demás guias.

# Pasos

## Paso 1: Instalar Postman
Lo primero que debemos hacer es descargar Postman desde la [página oficial](https://www.postman.com/downloads/) y lo instalamos como cualquier otro programa.

## Paso 2: Crear un Workspace

Primero vamos a crear un workspace. Este paso se puede omitir, solo es para organizar mejor el trabajo . Para ello vamos vamos a donde dice My workspace y despues en create new

![](https://github.com/Calevin/Conocimientos/blob/master/Imagenes/crear%20mock%20server%20postman/imagen%201.png)

Nos aparecerá el siguiente formulario en el cual solo completamos el nombre y continuamos:

![](https://github.com/Calevin/Conocimientos/blob/master/Imagenes/crear%20mock%20server%20postman/imagen%202.png) 

## Paso 3: Crear un nuevo Colleccion

Un collection nos sirve para agrupar un conjunto de request que usamos para testear APIs de otras aplicaciones. En nuestro caso no vamos a testear una API si no que vamos a mockear la respuesta. En el panel lateral izquierdo elegimos la opción Collections > new collection

![](https://github.com/Calevin/Conocimientos/blob/master/Imagenes/crear%20mock%20server%20postman/imagen%203.png)

Luego completamos el nombre y la descripción, y le damos en create:

![](https://github.com/Calevin/Conocimientos/blob/master/Imagenes/crear%20mock%20server%20postman/imagen%204.png)

## Paso 4: Crear un request

En el Collection que acabamos de crear damos click en `add request`

![](https://github.com/Calevin/Conocimientos/blob/master/Imagenes/crear%20mock%20server%20postman/imagen%205.png)

Completamos el nombre y la descripción, y guardamos el nuevo request:

![](https://github.com/Calevin/Conocimientos/blob/master/Imagenes/crear%20mock%20server%20postman/imagen%206.png)

## Paso 6: Añadir un Example Response

Como dije antes, los request en Postman nos sirven para testear APIs, pero lo que queremos nosotros es mockear la respuesta de una API. Para ello seleccionamos el request que acabamos de crear y luego el la opción examples damos click en add example

![](https://github.com/Calevin/Conocimientos/blob/master/Imagenes/crear%20mock%20server%20postman/imagen%207.png)

En el campo NAME agregamos un nombre para distinguir a este response.

![](https://github.com/Calevin/Conocimientos/blob/master/Imagenes/crear%20mock%20server%20postman/imagen%208.png)

En el cuadro de texto que esta mas abajo completamos los datos que queremos recibir como respuesta al hacer el request. 

![](https://github.com/Calevin/Conocimientos/blob/master/Imagenes/crear%20mock%20server%20postman/imagen%208%20y%20medio.png)

## Paso 7: Crear un MockServer

En el panel lateral izquierdo elegimos el request que habiamos creado y despues elegimos la opcion Mocks > create mock server

![](https://github.com/Calevin/Conocimientos/blob/master/Imagenes/crear%20mock%20server%20postman/imagen%209.png)

En el formulario agregamos un nombre y una descripción para el mock server y continuamos

![](https://github.com/Calevin/Conocimientos/blob/master/Imagenes/crear%20mock%20server%20postman/imagen%2010.png)

Luego nos aparecerá esta pantalla. Aquí simplemente le damos a close

![](https://github.com/Calevin/Conocimientos/blob/master/Imagenes/crear%20mock%20server%20postman/imagen%2011.png)

Para que nuestro mock server se ocupe de devolver los datos del response que habíamos creado antes, vamos al panel lateral, elegimos el mock server y copiamos su url con la opción que se ve en la imagen

![](https://github.com/Calevin/Conocimientos/blob/master/Imagenes/crear%20mock%20server%20postman/imagen%2012.png)

Después vamos al response que habíamos creado y pegamos la ruta del mock server en el campo example request. Como sufijo podemos completar lo que mas nos convenga. En mi caso voy a completar la ruta con api/notas-credito que es la misma ruta que mi aplicación utiliza para solicitar notas de crédito a una API.

![](https://github.com/Calevin/Conocimientos/blob/master/Imagenes/crear%20mock%20server%20postman/imagen%2013.png)

Luego si vamos al request y enviamos una petición a la ruta que acabamos de construir

![](https://github.com/Calevin/Conocimientos/blob/master/Imagenes/crear%20mock%20server%20postman/imagen%2014.png)

Obtendremos los datos que habíamos definido en el response

![](https://github.com/Calevin/Conocimientos/blob/master/Imagenes/crear%20mock%20server%20postman/imagen%2015.png)
