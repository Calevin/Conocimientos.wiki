###  Java 9 (Lanzado el 21 de septiembre de 2017)

1. Módulos (Jigsaw - JEP 261):
   - Introduce el concepto de módulos para modularizar y encapsular el código.
   - Facilita la creación, mantenimiento y distribución de bibliotecas y aplicaciones.

2. Interfaz Privada (JEP 213):
   - Permite la definición de métodos privados en interfaces.
   - Facilita la evolución de las interfaces sin romper la compatibilidad.

3. Método `private` en Interfaces (JEP 275):
   - Introduce la posibilidad de definir métodos privados en interfaces.
   - Facilita la reutilización de código en las interfaces.

###  Java 10 (Lanzado el 20 de marzo de 2018)

1. Inferencia de Tipo de Variables Locales (JEP 286):
   - Introduce la palabra clave `var` para inferir automáticamente el tipo de variables locales.
   - Mejora la legibilidad y reduce la redundancia en la declaración de variables.

2. Colecciones Inmutables (JEP 269):
   - Introduce fábricas de colecciones inmutables para Listas, Conjuntos y Mapas.
   - Facilita la creación de estructuras de datos inmutables.

3. Mejoras en la Clase Optional (JEP 300):
   - Introduce nuevos métodos para trabajar con `Optional` de manera más concisa.

###  Java 11 (Lanzado el 25 de septiembre de 2018)

1. Loom (JEP 286):
   - Introduce Project Loom para mejorar la concurrencia en Java con hilos virtuales.
   - Facilita la programación concurrente y reduce la necesidad de hilos nativos.

2. HTTP Client (JEP 321):
   - Introduce una API moderna y flexible para realizar peticiones HTTP.
   - Reemplaza la antigua clase `HttpURLConnection`.

3. Cadena de Texto (JEP 334):
   - Introduce el método `strip` para eliminar espacios en blanco alrededor de una cadena.
   - Facilita la manipulación y comparación de cadenas de texto.

###  Java 12 (Lanzado el 19 de marzo de 2019)

1. Switch Expressions (JEP 325):
   - Mejora las expresiones `switch` para permitir el uso de valores de retorno y eliminación de código repetitivo.

2. Text Blocks (JEP 326):
   - Introduce una nueva forma de definir cadenas de texto multilínea de manera más legible.

3. `Compact Number Formatting` (JEP 354):
   - Introduce formatos compactos para números que facilitan su legibilidad.

###  Java 13 (Lanzado el 17 de septiembre de 2019)

1. Text Blocks (JEP 355):
   - Continúa mejorando la funcionalidad de Text Blocks introducida en Java 12.

2. Cambios en `NullPointerException` (JEP 358):
   - Mejora la trazabilidad y la información de las excepciones `NullPointerException`.

###  Java 14 (Lanzado el 17 de marzo de 2020)

1. Patrones de Cambio (Switch Expressions - JEP 361):
   - Introduce patrones de cambio mejorados para reducir la duplicación de código.

2. Registros (Records - JEP 359):
   - Introduce una nueva forma de definir clases de datos inmutables de manera concisa.

3. Palabra Clave `instanceof` para Type Patterns (JEP 305):
   - Permite el uso de `instanceof` con patrones de tipo en declaraciones `switch` y `if`.

###  Java 15 (Lanzado el 15 de septiembre de 2020)

1. Sealed Classes (JEP 360):
   - Introduce clases selladas para controlar qué clases pueden ser subclases de una clase dada.
   - Mejora la seguridad y la encapsulación en el diseño de clases.

2. Patrones de Cambio (Switch Expressions - JEP 361):
   - Continúa mejorando las expresiones `switch` para admitir patrones más flexibles.

3. Registros (Records - JEP 384):
   - Mejora la capacidad de registros al permitir campos privados y no finales.

###  Java 16 (Lanzado el 16 de marzo de 2021)

1. Patrones de Instanciaof en Expresiones Switch (JEP 

###  Java 17 (Lanzado el 14 de septiembre de 2021)

1. Patrones de Coincidencia (Pattern Matching) para `switch` (JEP 406):
   - Continúa mejorando las expresiones `switch` para facilitar la extracción de datos y ejecución de código basado en patrones.

2. Compatibilidad con `sealed` en Interfaces (JEP 411):
   - Amplía el uso de clases selladas (`sealed`) para incluir interfaces y enumeraciones.
   - Aumenta la flexibilidad y control en la jerarquía de tipos.

3. Patrones de Coincidencia (Pattern Matching) para `switch` (Preview) (JEP 394):
   - La característica de patrones de coincidencia en `switch` se presenta como vista previa para evaluación y pruebas.

4. Recolector de Basura (Garbage Collector) ZGC Mejorado (JEP 376):
   - Introduce mejoras en el recolector de basura ZGC para reducir aún más las pausas y mejorar el rendimiento general.

5. Recolector de Basura (Garbage Collector) Shenandoah Mejorado (JEP 407):
   - Ofrece mejoras en el rendimiento y escalabilidad del recolector de basura Shenandoah.

6. Patrón `foreign function & memory API` (JEP 419):
   - Introduce una API para trabajar con funciones externas y memoria fuera del ámbito de Java, mejorando la interoperabilidad.

7. `Foreign Function & Memory API` (Preview) (JEP 420):
   - Presenta la API de función externa y memoria como vista previa, permitiendo su evaluación y uso antes de su adopción completa.

8. Clases Anidadas en Interfaces (JEP 401):
   - Permite la definición de clases anidadas dentro de interfaces, mejorando la estructura del código.

9. `Deprecate and Remove` (JEP 413):
   - Elimina varios elementos y características obsoletas y en desuso para mejorar la mantenibilidad y claridad.

10. Otros cambios menores y mejoras de rendimiento.