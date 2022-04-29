## Tablas Simples
La estructura del árbol DOM más simple para una tabla sería similar a la siguiente:

* Una etiqueta <table> que contiene toda la tabla.
* Como hijos directos, tantas etiquetas como fijas queramos que tenga nuestra tabla.
* Dentro de cada filas tantas celdas ( o ) como queramos que tengan nuestras filas.La única diferencia entre estas dos es que el contenido en la segunda se presenta centrado y el texto en negrita.

NOTAS:
* Si no coinciden el número de celdas en todas las filas veremos que suceden cosas "extrañas".
* La anchura de las celdas de una misma columna será la anchura de la más ancha de la columna.
* La altura de las celdas de una misma fija será la altura de la más alta de la fila.
```html
    <table>
        <tr>
            <th>Nombre</th>
            <th>Apellidos</th>
            <th>Dirección</th>
        </tr>
        <tr>
            <td>Pepe</td>
            <td>Pérez</td>
            <td>Aquí</td>
        </tr>
    </table>
```