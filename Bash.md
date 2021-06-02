# Bash
 Primer poner la shebang
```bash
#!/bin/bash
VARIABLE="Valor de la variable, que en este caso es un string."
echo $VARIABLE
# Ejecutar pwd
pwd

# Guardar el resultado de pwd en una variable
$COPY_PWD=$(pwd)
```

## Variables de entorno
 Las variables de entorno son un conjunto de variables globales en nuestros sistemas que nos permiten acceder de forma más fácil a una ruta o un conjunto de comandos difíciles de recordar. Podemos usarlas en la terminal y en los archivos de bash.

El comando env nos permite ver todas las variables de entorno de nuestro sistema.

https://tldp.org/LDP/Bash-Beginners-Guide/html/sect_07_01.html