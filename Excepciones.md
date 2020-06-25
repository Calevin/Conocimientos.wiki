## Definición
 Un procedimiento tiene entradas definidas, salidas definidas y un objetivo 
(**responsabilidad**).

 Preferentemente debe tener solo una **responsabilidad**.

 Una excepción se da en el caso de que el procedimiento no pueda cumplir el objetivo, no pueda cumplir su responsabilidad.

Dos escenarios:
* El procedimiento hace lo que tiene que hacer
* No hace nada y comunica la razón de porque no pudo hacer nada.

## Ejemplo: Búsqueda con filtros
 Procedimiento: El usuario realiza una búsqueda al origen de datos definiendo uno o varios filtros.

 Responsabilidad: Traer los datos que cumplen dichos filtros.

 **Casos esperables:**
* Encontrar los datos correspondientes.
* No encontrar ningún dato correspondiente.

 **Casos Excepcionales:**
* No poder acceder al origen de los datos.

### Flujo:
### Caso: Búsqueda con resultados
 Se devuelve el/las entidades correspondientes .

### Caso: Búsqueda sin resultados
#### Opción A) Devolver null.
 Ventajas:
* No se asigna recursos
 Desventajas:
* Tratamiento de null como posible salida.
#### Opción B)  Devolver una lista vacía.
* Asignación de recursos (lista vacía) para representar vacío.
* No tratamiento de null

### Caso: No se puede acceder al origen de datos
 Se devuelve una excepción con el mensaje correspondiente.

### Fuentes:
http://xurxodev.com/desde-donde-comunicar-o-tratar-situaciones-de-error/