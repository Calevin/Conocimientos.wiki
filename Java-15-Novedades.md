### **1. Patrones de Cambio en `switch` (JEP 361)**:
   - Permite la declaración de múltiples constantes por caso y la eliminación de la necesidad de la palabra clave `break`.
   - Facilita la expresión de lógica compleja y reduce la repetición de código.
   
```java
public class SwitchExpressionExample {

    public static void main(String[] args) {
        String day = "Tuesday";
        String dayType = switch (day) {
            case "Monday", "Tuesday", "Wednesday", "Thursday", "Friday" -> "Weekday";
            case "Saturday", "Sunday" -> "Weekend";
            default -> "Invalid day";
        };
        System.out.println("Day type: " + dayType);
    }
}
```
### **2. Patrones de Texto (JEP 378)***:
- Introduce métodos Pattern para realizar coincidencias de patrones y extracciones en cadenas de texto.
- Simplifica el trabajo con expresiones regulares y manipulación de texto.
```Java
import java.util.regex.Pattern;
import java.util.regex.MatchResult;

public class TextPatternExample {

    public static void main(String[] args) {
        String input = "Hello 123 Java";
        Pattern pattern = Pattern.compile("(\\w+) (\\d+) (\\w+)");
        pattern.matcher(input).results().forEach(TextPatternExample::processMatch);
    }

    private static void processMatch(MatchResult matchResult) {
        System.out.println("Match: " + matchResult.group());
        System.out.println("First word: " + matchResult.group(1));
        System.out.println("Number: " + matchResult.group(2));
        System.out.println("Second word: " + matchResult.group(3));
    }
}

```
### **3. Sealed Classes (JEP 360)**:
Introduce clases selladas que restringen las subclases permitidas y proporcionan un control más estricto sobre la jerarquía de clases.
```Java
public sealed class Shape permits Circle, Rectangle, Triangle {
    // Clase sellada
}

final class Circle extends Shape {
    // Subclase permitida
}

final class Rectangle extends Shape {
    // Subclase permitida
}

class Triangle extends Shape {
    // Subclase permitida
}

class Square extends Shape {
    // Error: Subclase no permitida
}

```
### **4. Implementación de Pattern Matching para instanceof (JEP 375)**:
Amplía la funcionalidad de instanceof para incluir patrones y realizar conversiones en una sola expresión.
```Java
public class PatternMatchingExample {

    public static void main(String[] args) {
        Object obj = "Hello";

        if (obj instanceof String s && s.length() > 5) {
            System.out.println("Es una cadena larga: " + s);
        } else {
            System.out.println("No es una cadena larga.");
        }
    }
}
```
### **5. Características de Vista Previa**:
- La característica de patrones de cambio en switch introducida en Java 12 y 13 ahora es compatible con vista previa en Java 15.
- Pattern Matching for instanceof`` también se presenta como vista previa en esta versión.

### **6. Deprecaciones y Eliminaciones (JEP 390, JEP 393)**:
- Deprecaciones en APIs y características obsoletas.
- Eliminación de APIs obsoletas, incluyendo RMI Activation y ciertas clases de java.security.

### **7. Otras Mejoras y Rendimiento**.

### Links
[20 Reasons to Move On from Java 8](https://dev.to/awwsmm/20-reasons-to-move-on-from-java-8-1dio)

[What to Expect in Java 15](https://medium.com/javarevisited/what-to-expect-in-java-15-a62d0033beb9)