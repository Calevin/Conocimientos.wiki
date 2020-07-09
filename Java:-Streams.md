## Definición
* Es un método conveniente de iterar sobre colecciones de una manera declarativa (definir **que** necesito y no **como** lo necesito).
* Es una secuencia de elementos de una fuente que soporta operaciones para el procesamiento de sus datos.

## Comparación entre Collections y Stream

| Collections            | Streams       |
|:---------------------- |-----------------------:|
| Secuencia de elementos | Secuencia de elementos |
| Calculo al construir   | Calculo al iterar |
| Los datos están almacenados | Se calculan en tiempo de ejecución |
| Iteración externa | Iteración interna |
| Tamaño finito     | Tamaño infinito |


## Características
* Necesitan un origen de datos
* No almacenan elementos, lo calculan a demanda
* Interfaz de secuencia de elementos
* Con foco en procesamiento (no en almacenaje)
* Se procesan bajo de demanda (lazy)
* Solo se recorren una vez
* Pueden ser infinitos
* Soportan paralelismo[1] (aprovechan el multinucleo)
* Heredan de *AutoCloseable* por lo tanto pueden usarse en un *Try with Resources*

[1] ¿Cuando usarlo? cuando los pasos sean sin estado (stateless) e independientes...

## Anatomía de un Stream
 El Stream Pipeline se divide en 3 partes
 
**1. Fuente (solo uno)**

* A partir de colecciones
* Directamente de valores
* Generadores (Streams infinitos): Stream.interate(0, number -> number + 2)
* Resources (por ejemplo archivos): Files.lines(Paths.get("readme.txt"));
* Rangos de stream

**2. [Operaciones Intermedias (es opcional)](https://github.com/Calevin/Conocimientos/wiki/Java:-Streams:-Operaciones-Intermedias)**
* Filter

 Produce un stream que solo contiene los elementos que cumplen con el predicate.

```Java
 Stream<T> filter(Predicate<? super T> predicate);
```
* Map

 Produce un stream en el que cada elemento del  stream original está asociado a un nuevo valor.

```Java
 <R> Stream<R> map(Function<? super T, ? extends R> mapper);
```
* Order

* Function

* Sorted

 Produce un stream con los elementos ordenados.
```Java
 Stream<T> sorted(Comparator<? super T> comparator);
 Stream<T> sorted(); //Usa comparator por defecto
```
* Distinct

 Produce un stream nuevo que contiene solo elementos únicos.

* Limit

 Produce un stream con el numero especificado de elementos.

* Peek
```Java
Stream<T> peek(Consumer<? super T> action);
```
**3. Operación final (solo uno)**

 Esta operación inicia el procesamiento de las operaciones intermedias.
 Siempre producen un resultado, pueden retornar un objeto, una colección o nada/void (usando Optional)

* **sum** (solo en IntStream/LongStream/DoubleStream)

 Retorna la suma
 
* toArray

 Crea un arreglo con los resultados del stream

* forEach

 Realiza un procesamiento sobre cada elemento 

* collect 

 Crea una colección de elementos que contienen los resultados de las operaciones anteriores del stream.
 Ejemplos: Collectors.toList, Collectors.toSet, Collectors.toMap.

* Reduce

 Reduce los elementos del stream a **un solo** valor medianto una función de acumulación.

```Java
//T,U -> R
Optional<T> reduce(BinaryOperator<T> accumulator);
```
* Min/Max
Devuelven el valor menor/mayor de los elementos

```Java
Optional<T> min(Comparator<? super T> comparator);
Optional<T> max(Comparator<? super T> comparator);
```

* Average

 Calcula el promedio de los elementos

* Count

 Devuelve el numero de elementos


* findFirst

 Encuentra el primero que cumple la condición

* findAny

 Encuentra cualquier elemento que cumpla la condición

* anyMatch/allMatch/noneMatch

 Devuelve un boolean en caso de que cumplan alguno, todos o ninguno la condición

```Java
boolean anyMatch(Predicate<? super T) predicate);
boolean allMatch(Predicate<? super T) predicate);
boolean noneMatch(Predicate<? super T) predicate);
```

### Ejemplo con clases anonimas
```Java
Stream<Integer> numerosStream = numeros.stream()
    .filter(new Predicate<Integer>() {
        @Override
        public boolean test(Integer numero){
            return numero % 2 == 0;
        }
    })
    .map(new Function<Integer, Integer>() {
        @Override
        public Integer apply(Integer numero){
            return numero * 2;
        }
    })
    .forEach(new Consumer<Integer>){
        @Override
        public void accept(Integer numero){
            System.out.println(numero);
        }
    })
;
```

### Ejemplo con lambda
```Java
Stream<Integer> numerosStream = numeros.stream()
    .filter(numero -> numero % 2 == 0)
    .map(numero -> numero * 2)
    .forEach(System.out::println);
```

### Maneras de crear streams
* Método "of": **Stream.of(T t)** o **Stream.of(T... values)**
```Java
Stream<String> abecedario = Stream.of("a", "b", "c");

Stream<Integer> numeros = Stream.of(1, 2, 3);
```

* Método "builder":
```Java
Stream<Empleado> streamEmpleados = Stream.<Empleados>builder()
    .add(new Empleado("Seba"))
    .add(new Empleado("Jose"))
    .add(new Empleado("Mauro"))
    .build();
```

* Método **rangeClosed(int startInclusive, int endInclusive)** o **range(int startInclusive, int endExclusive)**
```Java
IntStream primerosVeite = IntStream.rangeClosed(1, 20);
primerosVeite.forEach(System.our::println);
```

* Método **iterate(T seed, UnaryOperator<T> f)**
```Java
IntStream primerosDiez = IntStream.iterate(1, n -> n + 1).limit(10);
primerosDiez .forEach(System.our::println);

IntStream primerosDiezDespuesDe100 = IntStream
    .iterate(1, n -> n + 1)
    .skip(100)
    .limit(10);

primerosDiez.forEach(System.our::println);
```

* Método **generate(Supplier<T> s)**
```Java
 Stream.generate(Math::random)
    .limit(5)
    .forEach(System.our::println);
```

*  A partir de **Arrays** o **Collections**
```Java
IntStream streamNumeros = Arrays.stream(new int[] {1,2,3,4,5});

Stream<String> nombres = Arrays.stream(new String[] {"Seba", "Jose", "Mauro"});

//Las implementaciones de Collections tienen el metodo .stream()
Set<String> nombres = new HashSet<>();
nombres.add("Seba");

nombres.stream.forEach(System.our::println);

List<Empleado> empleado = new ArrayList<>();
empleado.add(new Empleado());

empleado.forEach(System.out::println);
```

* A partir de Strings
```Java
String nombres = "Sebastian, Jose, Mauro";
Pattern.compile(", ")
    .splitAsStream(nombres)
    .forEach(System.out::println);
```

* A partir de Archivos
```Java
Path pathArchivo = Paths.get("Archivo.txt");

try(Stream<String> lineas = Files.lines(pathArchivo)){
    lineas.forEach(System.out::println);
} catch {
    e.printStackTrace();
}

```

### Fuentes:
https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html