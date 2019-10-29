### Características
Esta operación inicia el procesamiento de las operaciones intermedias. 

Siempre producen un resultado, pueden retornar un objeto, una colección o nada/void (usando Optional)

* **sum** (solo en IntStream/LongStream/DoubleStream)

 Retorna la suma

* **Min**
Devuelven el valor menor de los elementos

```Java
Optional<T> min(Comparator<? super T> comparator);
OptionalInt mix() //en IntStream
OptionalLong mix() //en LongStream
OptionalDouble mix() //en DoubleStream
```

* **Max**
Devuelven el valor mayor de los elementos

```Java
Optional<T> max(Comparator<? super T> comparator);
OptionalInt max() //en IntStream
OptionalLong max() //en LongStream
OptionalDouble max() //en DoubleStream

empleados.
    .stream()
    .max(
        (e1, e2) -> (e1.getSalario().compareTo(e2.getSalario()))
    .forEach(System.out::println);   
```

* toArray

 Crea un arreglo con los resultados del stream

* forEach

 Realiza un procesamiento sobre cada elemento 

* collect 

 Crea una colección de elementos que contienen los resultados de las operaciones anteriores del stream.
 Ejemplos: Collectors.toList, Collectors.toSet, Collectors.toMap.

* Reduce

 Reduce los elementos del stream a **un solo** valor mediante una función de acumulación.

```Java
//T,U -> R
Optional<T> reduce(BinaryOperator<T> accumulator);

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

