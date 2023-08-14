_Java 17 fue lanzado el 14 de septiembre de 2021 y es una versión LTS_

### **1. Patrones de Cambio (JEP 406)**:
 Mejora el uso de expresiones de cambio, permitiendo la captura de varias variables en un solo patrón.
```Java
String dayOfWeek = "Monday";
int dayValue = switch (dayOfWeek) {
    case "Monday", "Tuesday", "Wednesday", "Thursday", "Friday" -> 1;
    case "Saturday", "Sunday" -> 2;
    default -> 0;
};
```

### **2. Patrones de Flujo (JEP 405)**:
 Introduce patrones de flujo para simplificar la escritura de código de flujo de datos con expresiones lambda y métodos de Streams.
```Java
List<Integer> numbers = List.of(1, 2, 3, 4, 5);
List<String> strings = numbers.stream()
    .map($ -> "Number: " + $)
    .toList();
```
### **3. Mejoras en el Manejo de Memoria (JEP 338, JEP 376)**:
Introduce mejoras en el sistema de manejo de memoria para mejorar el rendimiento y reducir la latencia en aplicaciones con gran cantidad de datos.

### **4. Nuevo Recolector de Basura (JEP 333, JEP 410)**:
 Introduce el recolector de basura ZGC mejorado, que ofrece un rendimiento más predecible y tiempos de recolección más cortos.

### **5. Patrones de Código Fuente (JEP 395)**:
 Agrega una nueva sintaxis para expresiones "código fuente", permitiendo la manipulación y generación de código Java de manera más eficiente.

### **6. Vectores Simd (JEP 338)**:
Introduce operaciones vectoriales para acelerar el procesamiento paralelo y las operaciones matemáticas en la plataforma Java.

### **7. Cambios en Deprecaciones y Eliminaciones (JEP 411, JEP 412)**:
 Elimina varios componentes y características obsoletos y en desuso para mantener la plataforma más limpia y eficiente.

### **8. Otras Mejoras y Optimizaciones Menores**:
 Java 17 también incluye varias mejoras menores y optimizaciones en el rendimiento general y la estabilidad del lenguaje y la plataforma.

