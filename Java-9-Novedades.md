_Java 9 fue lanzado el 21 de septiembre de 2017._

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

* takeWhile: Toma elementos del flujo mientras se cumpla una condición y detiene cuando la condición no se cumple:

```Java
List<Integer> numbers = Arrays.asList(2, 4, 6, 7, 8, 10);
List<Integer> evenNumbers = numbers.stream()
    .takeWhile(n -> n % 2 == 0)
    .collect(Collectors.toList());

System.out.println(evenNumbers); // Output: [2, 4, 6]

```

* dropWhile: Omite elementos del flujo mientras se cumpla una condición y luego toma los restantes:

```Java
List<Integer> numbers = Arrays.asList(1, 3, 5, 6, 7, 9);
List<Integer> afterOdd = numbers.stream()
    .dropWhile(n -> n % 2 != 0)
    .collect(Collectors.toList());

System.out.println(afterOdd); // Output: [6, 7, 9]
```

* ofNullable: Crea un flujo a partir de un elemento, incluyendo elementos no nulos y excluyendo elementos nulos:

```Java
String[] names = {"Alice", null, "Bob", null, "Carol"};
List<String> nonNullNames = Arrays.stream(names)
    .flatMap(name -> Stream.ofNullable(name))
    .collect(Collectors.toList());

System.out.println(nonNullNames); // Output: [Alice, Bob, Carol]
```

* iterate: Ahora la función iterate en Stream permite proporcionar una condición de finalización además de la función generadora:
```Java
List<Integer> powersOfTwo = Stream.iterate(1, n -> n <= 64, n -> n * 2)
    .collect(Collectors.toList());

System.out.println(powersOfTwo); // Output: [1, 2, 4, 8, 16, 32, 64]
```

* dropWhile: Permite eliminar elementos repetidos del flujo mientras cumplan una condición:

```Java
List<Integer> numbers = Arrays.asList(1, 2, 2, 3, 3, 3, 4, 5, 5);
List<Integer> distinctNumbers = numbers.stream()
    .dropWhile((curr, next) -> curr == next)
    .collect(Collectors.toList());

System.out.println(distinctNumbers); // Output: [2, 3, 4, 5]

```

### 5. **Factory Methods para Colecciones Inmutables**:
 Nuevos métodos de fábrica en interfaces de colecciones para crear colecciones inmutables.

* Crear una Lista Inmutable usando List.of
```Java
List<String> fruits = List.of("Apple", "Banana", "Orange");
// fruits.add("Grapes"); // Esto generaría una UnsupportedOperationException

```
* Crear un Conjunto Inmutable usando Set.of:
```Java
Set<Integer> numbers = Set.of(1, 2, 3, 4, 5);
// numbers.add(6); // Esto generaría una UnsupportedOperationException
```
* Crear un Mapa Inmutable usando Map.of:
```Java
Map<String, Integer> ageMap = Map.of("Alice", 30, "Bob", 25, "Carol", 35);
// ageMap.put("David", 40); // Esto generaría una UnsupportedOperationException
```
* Crear un Mapa Inmutable con más elementos usando Map.ofEntries:
```Java
Map<String, String> countryCodes = Map.ofEntries(
    Map.entry("USA", "United States"),
    Map.entry("CAN", "Canada"),
    Map.entry("AUS", "Australia")
);
// countryCodes.put("UK", "United Kingdom"); // Esto generaría una UnsupportedOperationException

```

### 6. **API de Proceso**:
 Clase `ProcessHandle` para información y control de procesos en ejecución.
```Java
import java.util.List;

public class ProcessInfoExample {
    public static void main(String[] args) {
        // Obtener información sobre los procesos en ejecución
        List<ProcessHandle> processes = ProcessHandle.allProcesses().toList();
        
        System.out.println("Lista de procesos en ejecución:");
        for (ProcessHandle process : processes) {
            ProcessHandle.Info info = process.info();
            System.out.println("PID: " + process.pid());
            System.out.println("Comando: " + info.command().orElse("Desconocido"));
            System.out.println("Usuario: " + info.user().orElse("Desconocido"));
            System.out.println("CPU: " + info.totalCpuDuration().orElse("Desconocido"));
            System.out.println("------------------------------------------------");
        }
    }
}

```
### 7. **Métodos Privados en Interfaces**:
 Definición de métodos privados en interfaces para compartir código común.

### 8. **Mejoras en el Recolector de Basura**:
 Mejoras en el recolector de basura G1, incluyendo soporte para recopilación incremental.

### 9. **API HTTP/2**:
 Nueva API `HttpClient` que admite el protocolo HTTP/2.

### 10. **Métodos "Diamond" para Tipos Genéricos**:
 Uso de "diamantes" (`<>`) con tipos genéricos en la creación de instancias.

```Java
Antes:
List<String> nombres = new ArrayList<String>();
Despues:
List<String> nombres = new ArrayList<>();
Antes:
Map<String, List<Integer>> map = new HashMap<String, List<Integer>>();
Despues:
Map<String, List<Integer>> map = new HashMap<>();
```
