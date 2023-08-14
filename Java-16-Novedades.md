_Java 16 fue lanzado el 16 de marzo de 2021._

### **1. Patrones de Cambio (Switch Expressions - JEP 394)**:
   - Se mejora la sintaxis de las expresiones `switch` para permitir el uso de múltiples etiquetas `case` con un solo bloque de código.
```Java
        int dayOfWeek = 3;

        String dayType = switch (dayOfWeek) {
            case 1, 2, 3, 4, 5 -> "Weekday";
            case 6, 7 -> "Weekend";
            default -> "Invalid day";
        };

        System.out.println("Day type: " + dayType);
```

### **2. Patrones de Patrón (Pattern Matching for Switch - JEP 405)**:
- Introduce patrones de patrón en las expresiones switch para permitir patrones más flexibles y expresivos.
```Java
        Object obj = "Hello";

        switch (obj) {
            case String s -> System.out.println("Es una cadena: " + s);
            case Integer i -> System.out.println("Es un entero: " + i);
            case Double d -> System.out.println("Es un double: " + d);
            default -> System.out.println("Tipo desconocido");
        }
```
### **3. ZGC Concurrent Thread-Stack Processing (JEP 376)**:
- Mejora la eficiencia del recolector de basura ZGC al procesar las pilas de hilos de forma concurrente.

### **4. Foreign Function & Memory API (JEP 412)**:
- Introduce una API experimental para interactuar con código nativo y administrar memoria fuera del heap de Java.

### **5. Deprecaciones y Eliminaciones (JEP 396, JEP 397)**:
- Se eliminan características y APIs obsoletas y en desuso, como SecurityManager y ciertas clases relacionadas con RMI.

### **6. Características de Vista Previa**:
- La característica de patrones de patrón introducida en Java 16 ahora es compatible con vista previa en esta versión.

### **7. Mejoras en los GC (JEP 376, JEP 387)**:
- Se introducen mejoras en los recolectores de basura ZGC y Shenandoah para mejorar el rendimiento y la eficiencia en diferentes situaciones.

### **8. Cambios en hilos (JEP 394, JEP 395)**:
- Se introducen mejoras en la gestión y sincronización de hilos para mejorar la eficiencia y la seguridad.

### **9. Polimorfismo de Patrones (JEP 394)**:
- Se mejora la funcionalidad de patrones de patrón, permitiendo más flexibilidad en las coincidencias de patrones.

### 10. Otros cambios menores y mejoras de rendimiento...

