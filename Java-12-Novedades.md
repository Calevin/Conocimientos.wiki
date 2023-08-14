_Java 12 fue lanzado el 19 de marzo de 2019._

### **1. Switch Expressions (Preview)**:
   Introduce una nueva sintaxis de expresión de switch que permite asignar valores a variables en lugar de solo ejecutar código.
```Java
public class SwitchExpressionExample {

    public static void main(String[] args) {
        int dayOfWeek = 3; // Wednesday
        
        String dayType = switch (dayOfWeek) {
            case 1, 2, 3, 4, 5 -> "Weekday"; // Multiple labels in one case
            case 6, 7 -> "Weekend";
            default -> throw new IllegalArgumentException("Invalid day of week");
        };
        
        System.out.println("Day type: " + dayType);
    }
}
```

### **2. Compact Number Formatting**:
   Agrega métodos para formatear números de manera compacta, lo que es útil para mostrar números grandes de manera legible.
```Java
import java.text.NumberFormat;
import java.util.Locale;

public class CompactNumberFormattingExample {

    public static void main(String[] args) {
        int population = 1000000;
        
        NumberFormat compactNumberFormat = NumberFormat.getCompactNumberInstance(Locale.US, NumberFormat.Style.SHORT);
        String formattedPopulation = compactNumberFormat.format(population);
        
        System.out.println("Formatted population: " + formattedPopulation); // Output: Formatted population: 1M
    }
}

```

### **3. Teeing Collector**:
   Introduce un nuevo colector que combina dos colectores en uno, permitiendo realizar dos operaciones en paralelo en los datos.
```Java
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.Stream;
import java.util.stream.Collectors.*;

public class TeeingCollectorExample {

    public static void main(String[] args) {
        List<Integer> numbers = List.of(1, 2, 3, 4, 5);

        var result = numbers.stream()
            .collect(Collectors.teeing(
                Collectors.summingInt(Integer::intValue),
                Collectors.averagingInt(Integer::intValue),
                (sum, average) -> "Sum: " + sum + ", Average: " + average
            ));

        System.out.println(result);
    }
}
```

En este ejemplo, el colector teeing() combina dos colectores en uno. El primer colector calcula la suma total de los números usando Collectors.summingInt(), mientras que el segundo colector calcula el promedio usando Collectors.averagingInt(). Luego, la función de combinación toma los resultados de los dos colectores y los une en un resultado final. El resultado será una cadena que muestra tanto la suma total como el promedio de los números.

### 4. **New String Methods**:
   Agrega nuevos métodos a la clase String, como transform(), indent(), describeConstable() y más.
```Java
        String text = "   Hello, world!   ";

        // transform() method: Converts text to uppercase and trims spaces
        String transformedText = text.transform(String::toUpperCase).trim();
        System.out.println("Transformed Text: " + transformedText); // Output: Transformed Text: HELLO, WORLD!

        // indent() method: Indents the text with 4 spaces
        String indentedText = text.indent(4);
        System.out.println("Indented Text:\n" + indentedText);
        /* Output:
           Indented Text:
               Hello, world!
        */

        // describeConstable() method: Describes the constable value of the text
        String description = text.describeConstable().toString();
        System.out.println("Description: " + description); // Output: Description: java.lang.StringLatin1[Hello, world!]
```

### 5. **JVM Constants API**:
   Proporciona una API para acceder a constantes definidas por la JVM, como el pool de constantes de tiempo de ejecución.

### 6. **New `ClassLoader` Methods (JEP 341)**:
 Introduce nuevos métodos para cargar clases de manera dinámica y crear instancias sin necesidad de reflection.

### 7. **Pattern Matching for instanceof (Preview)**:
   Introduce el concepto de "pattern matching" en la comparación de instancias y permite vincular variables en el proceso.

### 8.**Abortable Mixed Collections for G1**:
   Permite abortar las operaciones de recolección de basura en la JVM G1, lo que puede mejorar la latencia de las aplicaciones.

### 9. **Promptly Return Unused Committed Memory from G1**:
   Hace que la JVM G1 devuelva más rápidamente la memoria comprometida pero no utilizada al sistema operativo.

### 10. **Microbenchmark Suite**:
    Introduce una suite de pruebas de referencia para microbenchmarks, que facilita la evaluación de rendimiento.

### 11. **Remove the Applet API**:
    Elimina el API de applets, que se considera obsoleto y ya no es compatible.
