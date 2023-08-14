_Java 11 fue lanzado el 25 de septiembre de 2018._

### 1. Local-Variable Syntax for Lambda Parameters:
   Permite omitir los tipos de parámetros en las expresiones lambda, usando la misma sintaxis de var.
```Java
// Antes de Java 11
Function<Integer, String> convertir = (Integer num) -> {
    return String.valueOf(num);
};

// Con Local-Variable Syntax for Lambda Parameters en Java 11
Function<Integer, String> convertir = (var num) -> {
    return String.valueOf(num);
};

// También se puede aplicar en expresiones lambda más cortas
Consumer<String> imprimir = var mensaje -> System.out.println(mensaje);
Supplier<Double> obtenerNumero = () -> Math.random();

// Usando la sintaxis var con varios parámetros
BiFunction<Integer, Integer, Integer> suma = (var a, var b) -> a + b;

```
### 2. HTTP Client (Standard):
   Introduce una nueva API estándar para realizar solicitudes HTTP, ofreciendo una alternativa moderna al HttpURLConnection.

### 3. String Methods:
   Agrega varios nuevos métodos a la clase String, como strip(), isBlank(), lines(), repeat() y más.
```Java
// isBlank(): Verifica si la cadena está en blanco o solo contiene espacios
String str1 = "   ";
boolean isBlank = str1.isBlank(); // Devuelve true

// lines(): Divide la cadena en líneas y crea un Stream de líneas
String multiLineStr = "Line 1\nLine 2\nLine 3";
long lineCount = multiLineStr.lines().count(); // Devuelve 3

// strip(), stripLeading(), stripTrailing(): Eliminan espacios en blanco al principio y/o al final de la cadena
String str2 = "   Hola, mundo!   ";
String stripped = str2.strip();            // "Hola, mundo!"
String strippedLeading = str2.stripLeading();   // "Hola, mundo!   "
String strippedTrailing = str2.stripTrailing(); // "   Hola, mundo!"

// repeat(): Repite la cadena un número especificado de veces
String repeated = "Java ".repeat(3); // "Java Java Java "

```

### 4. New File Methods:
   Introduce nuevos métodos en la clase File para leer, escribir y manipular archivos.

### 5. Enhanced Deprecation:
   Proporciona información más detallada sobre los elementos deprecados en la documentación y mensajes de advertencia.

### 6. Epsilon: A No-Op Garbage Collector:
   Agrega un recolector de basura que no realiza ninguna operación, útil para pruebas de rendimiento y escenarios especiales.

### 7. Dynamic Class-File Constants:
   Permite constantes dinámicas en archivos de clase, lo que facilita la definición de valores constantes en tiempo de compilación.

### 8. New APIs for Nest-Based Access Control:
   Introduce nuevas API para soportar el control de acceso basado en grupos (nests) en archivos de clase.

### 9. Launch Single-File Source-Code Programs:
   Permite ejecutar programas de código fuente individuales sin necesidad de compilar previamente.

 Teniendo el siguiente archivo
```Java
public class MiPrograma {
    public static void main(String[] args) {
        System.out.println("Hola desde MiPrograma!");
    }
}
```
se puede ejecutar asi ```java MiPrograma.java``` (sin compilar previamente)

### 10. Unicode 10 and 11 Support:
    Actualiza el soporte Unicode a las versiones 10 y 11, incluyendo nuevos caracteres y propiedades.

### 11. Flight Recorder:
    Mueve Java Flight Recorder, una herramienta de monitoreo de rendimiento, a la plataforma Java SE.

### 12. Deprecate and Remove:
    Elimina varios módulos y características obsoletos, como Applet API, Java EE y más.

### Links
https://www.adictosaltrabajo.com/2019/05/21/migracion-de-java-8-a-java-11/

https://blog.codefx.org/java/java-11-migration-guide/#Removal-Of-Java-EE-Modules