## Características
Esta operación inicia el procesamiento de las operaciones intermedias. 

Siempre producen un resultado, pueden retornar un objeto, una colección o nada/void (usando Optional)

### Sum
Retorna la suma de todos los elementos (solo en IntStream/LongStream/DoubleStream).

### Min
Devuelven el menor valor de los elementos.

Firma:
```Java
Optional<T> min(Comparator<? super T> comparator);
OptionalInt mix() //en IntStream
OptionalLong mix() //en LongStream
OptionalDouble mix() //en DoubleStream
```

### Max
Devuelven el mayor valro de los elementos.

Firma:
```Java
Optional<T> max(Comparator<? super T> comparator);
OptionalInt max() //en IntStream
OptionalLong max() //en LongStream
OptionalDouble max() //en DoubleStream
```
Ejemplo:
```Java
empleados.
    .stream()
    .max(
        (e1, e2) -> (e1.getSalario().compareTo(e2.getSalario()))
    .forEach(System.out::println);   
```

### toArray

 Crea un arreglo con los resultados del stream.

### forEach

 Realiza un procesamiento sobre cada elemento.

### collect 

 Crea una colección de elementos que contienen los resultados de las operaciones anteriores del stream.

 Firma:
```Java
<R> R collect(Supplier<R> supplier,
              BiConsumer<R,? super T> accumulator,
              BiConsumer<R,R> combiner)
```

 Ejemplo _literal_:
```Java
//Supplier<ArrayList<String>> proveedor = () -> new ArrayList<>;
Supplier<ArrayList<String>> proveedor = ArrayList::new;

//BiConsumer<ArrayList<String>, String> acumulador = (lista, str) -> lista.add(str);
BiConsumer<ArrayList<String>, String> acumulador = ArrayList::add;
		
//BiConsumer<ArrayList<Empleado>, ArrayList<Empleado>> combinador 
//    = (lista1, lista2) -> lista1.addAll(lista2);
BiConsumer<ArrayList<String>, ArrayList<String>> combinador = ArrayList::addAll;

empleados.
    .stream()
    .map(Empleado::getNombre())
    .collect(proveedor, acumulador, combinador);
```
 Ejemplo _no literal_ **usar**: Collectors.toList, Collectors.toSet, Collectors.toMap.
```Java
//To list
List<Nombres> = 
    empleados.
    .stream()
    .map(Empleado::getNombre())
    .collect(Collectors.toList());

//To map
Map<Integer, Empleado> mapEmpleados = Empleado.empleadosParaTest()
    .stream()
    .collect(Collectors.toMap(Empleado::getId, p->p));
```
### Reduce

 Reduce los elementos del stream a **un solo** valor mediante una función de acumulación.

Firma:
```Java
//T,U -> R
Optional<T> reduce(BinaryOperator<T> accumulator);
```
Ejemplos:
```Java
List<Integer> numeros = Arrays.asList(1, 2, 3, 4 , 5 );
int suma = (int) numeros.stream()
    .filter(n -> n % 2 == 1)
    .mapToInt(n -> n * n)
    .reduce(0, Integer::sum);

//cuando el metodo reduce no tiene identity (primer parametro) devuelve un Optional
//para contemplar el caso de que un filter elimine todos los elementos 
//y no tenga "nada" que retornar.
OptionalInt sumatoriaSalarioOptional= Empleado.empleadosParaTest()
	.stream()
	.filter(e->e.getSalario()>1_000_000)
	.mapToInt(e->e.getSalario())
	.reduce((salario1, salario2)->salario1+salario2);

sumatoriaSalarioOptional.ifPresent(System.out::println);

//Reduce no solo sirve como acumulador, por ejemplo se puede
//usa un BiOperator que es una especialización de BiFunction
//En vez de acumular lo que se hace es ir almacenando el mayor
Optional<Documento> mayorVersion = Documento.documentosParaTest()
	.stream()
	.reduce(Versionable::esVersionMayor);
```

### Average

 Calcula el promedio de los elementos.

### Count

 Devuelve el numero de elementos.


### findFirst

 Encuentra el primero que cumple la condición.

### findAny

 Encuentra cualquier elemento que cumpla la condición.

### anyMatch/allMatch/noneMatch

 Devuelve un boolean en caso de que cumplan alguno, todos o ninguno la condición.

 Firmas:
```Java
boolean anyMatch(Predicate<? super T) predicate);
boolean allMatch(Predicate<? super T) predicate);
boolean noneMatch(Predicate<? super T) predicate);
```

### Fuentes:
https://docs.oracle.com/javase/8/docs/api/java/util/stream/Collectors.html