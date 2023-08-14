_Java 10 fue lanzado el 20 de marzo de 2018._

### 1. Local-Variable Type Inference (var):
   Introduce la inferencia de tipos de variables locales, lo que permite declarar variables
   sin especificar el tipo explícitamente utilizando la palabra clave 'var'.
```Java
// Antes de Java 10
String mensaje = "Hola, mundo!";
List<String> nombres = new ArrayList<String>();

// Con Local-Variable Type Inference (var) en Java 10
var mensaje = "Hola, mundo!";
var nombres = new ArrayList<String>();

// También se puede utilizar en bucles for-each
for (var nombre : nombres) {
    System.out.println(nombre);
}

// No se pierde la información del tipo
var numeros = List.of(1, 2, 3);

```

### 2. Garbage-Collector Interface:
   Introduce una interfaz para mejorar la modularidad del sistema de recolección de basura,
   permitiendo diferentes recolectores de basura a través de interfaces más claras.

### 3. Parallel Full GC for G1:
   Proporciona una versión paralela del recolector de basura G1 para reducir el tiempo
   de parada de aplicación en escenarios de recolección completa.

### 4. Application Class-Data Sharing:
   Permite la creación de archivos de archivo compartido que contienen datos de clase
   precompilados para mejorar el tiempo de arranque de la aplicación.

### 5. Experimental Java-Based JIT Compiler (Graal):
   Introduce el compilador Graal como una opción experimental de JIT para mejorar el
   rendimiento de ejecución de las aplicaciones Java.

### 6. Time-Based Release Versioning:
   Cambio en el esquema de numeración de versiones de Java, que ahora se basa en un
   calendario de lanzamientos regulares.

### 7. Thread-Local Handshakes:
   Permite a las aplicaciones pausar y reanudar hilos individualmente para mejorar
   la cooperación de hilos y reducir el impacto en el rendimiento.

### 8. Heap Allocation on Alternative Memory Devices:
   Permite la asignación de memoria en dispositivos de memoria alternativos (por ejemplo,
   memoria no volátil) en lugar de la memoria principal.

### 9. Consolidation of JDK Forest into a Single Repository:
   Combina el código fuente de JDK en un único repositorio para facilitar la colaboración y el desarrollo.

### 10. Additional Unicode Language-Tag Extensions:
    Introduce extensiones adicionales para las etiquetas de idioma Unicode para representar
    idiomas y regiones más específicos.

### 11. Root Certificates:
    Actualiza los certificados raíz en el JDK para mejorar la seguridad de las conexiones TLS.

### 12. Remove Native-Header Generation Tool (javah):
    Elimina la herramienta de generación de encabezados nativos javah, que ya no es necesaria
    con las mejoras en el sistema de tipos nativos.

### 13. Thread-Local Handshakes (JEP 312):
    Detalles adicionales sobre la mejora Thread-Local Handshakes.

### 14. Parallel Full GC for G1 (JEP 307):
    Detalles adicionales sobre la mejora Parallel Full GC for G1.