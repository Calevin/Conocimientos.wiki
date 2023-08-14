_Java 14 fue lanzado el 17 de marzo de 2020._

### **1. Patrones de Cambio (Switch Expressions - JEP 361)**:
   - Introduce patrones de cambio mejorados, permitiendo más flexibilidad en la coincidencia de casos y eliminando la necesidad de repeticiones de código.
```Java
        int dayOfWeek = 3;

        String dayType = switch (dayOfWeek) {
            case 1, 2, 3, 4, 5 -> "Weekday";
            case 6, 7 -> "Weekend";
            default -> "Invalid day";
        };

        System.out.println("Day type: " + dayType);
```

### **2. Registros (Records - JEP 359)**:
   - Introduce una nueva forma de definir clases de datos inmutables de manera concisa.
   - Automáticamente genera constructores, métodos `equals`, `hashCode` y `toString`.
```Java
public record Person(String name, int age) {
    // No es necesario definir campos ni constructores explícitos
}

public class RecordsExample {

    public static void main(String[] args) {
        Person person = new Person("Alice", 30);
        System.out.println("Person: " + person);

        // Acceso a los campos generados automáticamente
        String name = person.name();
        int age = person.age();
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);

        // Registros son inmutables
        // person.setName("Bob"); // Esto generará un error en tiempo de compilación
    }
}
```

### **3. Palabra Clave `instanceof` para Type Patterns (JEP 305)**:
   - Permite el uso de `instanceof` con patrones de tipo en declaraciones `switch` y `if`.
```Java
        Object obj = "Hello";

        switch (obj) {
            case String s -> System.out.println("Es una cadena: " + s);
            case Integer i -> System.out.println("Es un entero: " + i);
            default -> System.out.println("Tipo desconocido");
        }
```
En este ejemplo, la palabra clave instanceof no se utiliza explícitamente en el código, pero está implícitamente involucrada en la evaluación de los patrones de tipo en la declaración switch

### **4. Conversiones de Patrones (Pattern Matching for `instanceof` - JEP 368)**:
   - Introduce una forma más concisa de realizar conversiones de tipo seguras en expresiones `if` y `switch`.
```Java
        Object obj = "123";

        if (obj instanceof String str) {
            int intValue = Integer.parseInt(str);
            System.out.println("El valor entero es: " + intValue);
        } else {
            System.out.println("No es una cadena.");
        }
```
### **5. Biblioteca de Registro (JEP 368)**:
   - Introduce una nueva API de registro (SLF4J) para mejorar la forma en que se manejan los registros en las aplicaciones Java.
```Java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class LoggingExample {

    // Crear un logger
    private static final Logger logger = LoggerFactory.getLogger(LoggingExample.class);

    public static void main(String[] args) {
        // Usar el logger para imprimir mensajes
        logger.debug("Este es un mensaje de depuración.");
        logger.info("Este es un mensaje informativo.");
        logger.warn("Este es un mensaje de advertencia.");
        logger.error("Este es un mensaje de error.");
    }
}
```

### **6. Cambios en NullPointerException (JEP 358)**:
   - Continúa mejorando la información y trazabilidad en las excepciones `NullPointerException`.
```Java
public class NullPointerExceptionExample {

    public static void main(String[] args) {
        String name = null;
        System.out.println(name.length());
    }
}

```
 Mensaje
```
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "String.length()" on null
	at NullPointerExceptionExample.main(NullPointerExceptionExample.java:6)

```

### **7. APIs y Características Obsoletas (JEP 362)**:
   - Elimina varias características obsoletas y en desuso, como `SecurityManager` y ciertas clases relacionadas con RMI.

### **8. Características de Vista Previa**:
   - La característica `Switch Expressions` introducida en Java 12 y 13 ahora es compatible con vista previa en Java 14.
   - `Pattern Matching for `instanceof`` también se presenta como vista previa en esta versión.

### **9. Mejoras en los GC (JEP 364, JEP 365)**:
   - Introduce mejoras en los recolectores de basura (GC) G1 y ZGC para mejorar el rendimiento y la eficiencia en diferentes situaciones.

### **10. UTF-8 Charset (JEP 372)**:
    - Cambia la codificación de caracteres predeterminada de `ISO-8859-1` a `UTF-8` para archivos de propiedades y otros recursos.

### **11. Cambios en Deprecaciones y Eliminaciones (JEP 365)**:
    - Elimina características y APIs obsoletas y en desuso, como `SecurityManager` y clases relacionadas con RMI.

### **12. Polimorfismo de Patrones (JEP 375)**:
    - Introduce la capacidad de realizar coincidencias de patrones en expresiones `switch` y `instanceof` basadas en el tipo del valor.

### **13. API de Hilos (JEP 376)**:
    - Introduce mejoras en la API de hilos, como una forma más segura de interrumpir hilos bloqueados.

### **14. ZGC en macOS (JEP 377)**:
    - Hace que el recolector de basura ZGC esté disponible en macOS, proporcionando una mayor flexibilidad en las opciones de recolección de basura.

### **15**.
 Otros cambios menores y mejoras de rendimiento...

### Links
[New Features in Java 14 (baeldung)](https://www.baeldung.com/java-14-new-features)