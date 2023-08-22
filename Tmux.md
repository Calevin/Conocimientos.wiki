### Prefijo de Comando
Todos los comandos de tmux se inician presionando ```Ctrl + b```, seguido de otra tecla. Por ejemplo, para dividir la ventana horizontalmente, presionarías ```Ctrl + b```, seguido de ```%```.

```Ctrl + b```: Prefijo de Comando

### Comandos Básicos:

* ```%```: Dividir la ventana en paneles verticales.
* ```"```: Dividir la ventana en paneles horizontales.
* ```←``` / ```→``` / ```↑``` / ```↓```: Moverse entre los paneles.
* ```x```: Cerrar el panel actual.
* ```d```: Desconectar la sesión de tmux (se puede volver a unir con tmux attach-session -t <nombre_sesion>).

### Multiplexing:

* ```"```: Dividir la ventana horizontalmente.
* ```%```: Dividir la ventana verticalmente.
* ```o```: Cambiar el enfoque al siguiente panel.
* ```{``` / ```}```: Mover el panel actual a la izquierda / derecha.
* ```Spacebar```: Cambiar el diseño de los paneles.

### Copiar y Pegar:

* Presionar ```Ctrl + b```, seguido de ```[``` para entrar en el modo de selección.
* Usar las teclas de dirección para moverte y seleccionar el texto.
* Presionar ```Enter``` para copiar el texto seleccionado.
* Presionar ```Ctrl + b```, seguido de ```]``` para pegar el texto copiado.

### Sesiones y Ventanas:

* ```c```: Crear una nueva ventana.
* ```n```: Ir a la siguiente ventana.
* ```p```: Ir a la ventana anterior.
* ```0 - 9```: Ir a una ventana específica por número.
* ```s```: Mostrar una lista de sesiones.
* ```$```: Renombrar la sesión actual.