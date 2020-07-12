# Buenas Prácticas y Entorno de Desarrollo

## Crear llave SSH
Es una forma para autenticarnos (una firma) mediante criptografía asimétrica; se crean dos tipos de llaves:

Llave pública: puede compartirse. Crea un texto plano, ese contenido nos generará un texto cifrado.
Llave privada: no se comparte. Crea un texto plano que descifra el texto generado por la llave pública.
```
--Crea la llave:
ssh-keygen -t rsa -b 4096 -C "this is a key"
```
rsa: las iniciales de los creadores del algoritmo.
-b 4096: número de bits a usar.
-C "": comentario.
Se crearán dos llaves:

#### id_rsa: llave privada.
* cat id_rsa.pub: nos mostrará el contenido, nos va a permitir desencriptar los mensajes.
#### id_rsa.pub: llave pública.
* cat id_rsa.pub: nos mostrará el contenido, se usa para conectarnos a servidores.

# Link
[Curso](https://platzi.com/clases/prework/)