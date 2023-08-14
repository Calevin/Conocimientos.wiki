_Java 13 fue lanzado el 17 de septiembre de 2019._

### **1. Switch Expressions (JEP 354)**:
   - Introduce una nueva sintaxis para las expresiones `switch`, permitiendo asignaciones de variables en lugar de solo valores de retorno.
   - Ayuda a mejorar la legibilidad y concisión del código al reducir la duplicación.
```Java
public class SwitchExpressionsExample {

    public static void main(String[] args) {
        int dayOfWeek = 3; // Representa un día de la semana (1 para lunes, 7 para domingo)

        String dayName = switch (dayOfWeek) {
            case 1 -> "Lunes";
            case 2 -> "Martes";
            case 3 -> "Miércoles";
            case 4 -> "Jueves";
            case 5 -> "Viernes";
            case 6 -> "Sábado";
            case 7 -> "Domingo";
            default -> throw new IllegalArgumentException("Día de la semana inválido: " + dayOfWeek);
        };

        System.out.println("El día " + dayOfWeek + " es: " + dayName);
    }
}

```

### **2. Text Blocks (JEP 355)**:
   - Introduce una nueva forma de definir cadenas de texto largas y formateadas en Java.
   - Facilita la creación de cadenas multilínea sin la necesidad de concatenaciones y escapes molestos.
```Java
        String htmlContent = """
            <html>
                <head>
                    <title>Texto de Ejemplo</title>
                </head>
                <body>
                    <p>Este es un ejemplo de texto bloque en Java 13.</p>
                </body>
            </html>
            """;

        System.out.println(htmlContent);
```

3. Mejoras en NullPointerException (JEP 358):
   - Introduce cambios en el manejo y rastreo de excepciones `NullPointerException`.
   - Proporciona información más precisa sobre la causa de la excepción, lo que facilita la depuración.
```Java
        String text = null;

        try {
            int length = text.length();
            System.out.println("Longitud de la cadena: " + length);
        } catch (NullPointerException e) {
            System.out.println("Se produjo una NullPointerException: " + e.getMessage());
            System.out.println("Detalles del seguimiento:");
            StackTraceElement[] stackTrace = e.getStackTrace();
            for (StackTraceElement element : stackTrace) {
                System.out.println(element.toString());
            }
        }
```

4. Dynamic CDS Archives (JEP 350):
   - Permite la creación de archivos de clase dinámicos compartidos (CDS) para mejorar el rendimiento en tiempo de inicio.

5. Ranges and Indicators (JEP 368):
   - Introduce una nueva API de rango para representar rangos de valores.
   - Proporciona una forma más expresiva de trabajar con intervalos y valores dentro de rangos.
```Java
        // Crear un rango de números enteros usando la nueva API de rango
        IntStream intRange = IntStream.range(1, 6); // Rango desde 1 (inclusive) hasta 5 (exclusivo)
        intRange.forEach(System.out::println);

        System.out.println("----------");

        // Crear un rango de fechas usando la nueva API de rango y LocalDate
        LocalDate startDate = LocalDate.of(2023, 1, 1);
        LocalDate endDate = LocalDate.of(2023, 1, 6);
        LocalDate currentDate = startDate;
        
        while (!currentDate.isAfter(endDate)) {
            System.out.println(currentDate);
            currentDate = currentDate.plusDays(1);
        }
```
6. Deprecate and Remove Deprecated APIs (JEP 387):
   - Elimina varias APIs y características obsoletas de Java que ya no son recomendadas para su uso.

7. Switch Expressions (Preview) (JEP 354):
   - La mejora de switch expressions se introduce como una vista previa, permitiendo su uso y pruebas antes de convertirse en una característica completamente admitida en una versión futura.

8. Text Blocks (Preview) (JEP 355):
   - La funcionalidad de text blocks también se presenta como vista previa, permitiendo su adopción gradual y pruebas en el código.

9. Dynamic CDS Archives (Preview) (JEP 350):
   - Similarmente, la característica de Dynamic CDS Archives se presenta como una vista previa para su evaluación y adopción.

10. CDS Archive Re-Design (Preview) (JEP 341):
    - Otro aspecto de los archivos CDS se introduce como vista previa, buscando mejorar el rendimiento y la flexibilidad de esta característica.

11. ZGC (Z Garbage Collector) (JEP 333) mejorado:
    - ZGC se mejora para ofrecer un rendimiento aún mejor y latencias más bajas para aplicaciones que requieren una alta capacidad de respuesta.

12. Deprecations and Removals (JEP 362):
    - Se eliminan características y APIs obsoletas, como `SecurityManager` y `java.rmi`.
