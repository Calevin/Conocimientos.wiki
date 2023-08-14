### 1. **Módulos Java (Jigsaw)**:
 Introducción del sistema de módulos que modulariza y organiza el código de manera más eficiente.
### 2. **Interfaz de Módulos**:
 Declaración explícita de dependencias y exportaciones entre módulos usando `module-info.java`.
### 3. **JShell (Read-Eval-Print Loop - REPL)**:
 Herramienta interactiva para ejecutar y experimentar con fragmentos de código Java.

Ejecutar comando jshell 
```
jshell> int x = 10;
x ==> 10

jshell> int y = 20;
y ==> 20

jshell> int sum = x + y;
sum ==> 30

jshell> System.out.println("La suma es: " + sum);
La suma es: 30
```

### 4. **Mejoras en Streams API**:
 Métodos nuevos como `takeWhile`, `dropWhile`, `ofNullable`, que mejoran el procesamiento de colecciones.


### 5. **Factory Methods para Colecciones Inmutables**:
 Nuevos métodos de fábrica en interfaces de colecciones para crear colecciones inmutables.

### 6. **API de Proceso**:
 Clase `ProcessHandle` para información y control de procesos en ejecución.

### 7. **Métodos Privados en Interfaces**:
 Definición de métodos privados en interfaces para compartir código común.

### 8. **Mejoras en el Recolector de Basura**:
 Mejoras en el recolector de basura G1, incluyendo soporte para recopilación incremental.

### 9. **API HTTP/2**:
 Nueva API `HttpClient` que admite el protocolo HTTP/2.

### 10. **Métodos "Diamond" para Tipos Genéricos**:
 Uso de "diamantes" (`<>`) con tipos genéricos en la creación de instancias.
