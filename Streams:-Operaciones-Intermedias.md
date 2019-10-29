### Características

* Las operaciones intermedias siempre retornan otro Stream.
* Son encoladas hasta que una operación terminal sea invocada (son Lazy)
* Pueden ser sin estado o con estado.

### Tipos

* **filter**

 Produce un stream que solo contiene los elementos que cumplen con el [Predicate](https://github.com/Calevin/Conocimientos/wiki/Function:-Predicate) (se puede componer con _and_, _or_ o _negate_).

```Java
 Stream<T> filter(Predicate<? super T> predicate);

empleados
    .stream()
    .filter(e -> e.getEdad() > 21)
    .forEach(System.out:println); 
```

* **map y mapToDouble/mapToInt/mapToLong**

 Produce un stream en el que cada elemento del stream original está asociado a un nuevo valor.

```Java
 <R> Stream<R> map(Function<? super T, ? extends R> mapper);

empleados
    .stream()
    .map(e -> new Edad(e.getEdad()))
    .forEach(System.out::println); 
```
mapToDouble/mapToInt/mapToLong: Se deben utilizar para evitar el auto-boxing

* Order

* Function

* Sorted

 Produce un stream con los elementos ordenados.
```Java
 Stream<T> sorted(Comparator<? super T> comparator);
 Stream<T> sorted(); //Usa comparator por defecto

Documento.documentosParaTest()
		.stream()
		.sorted(Comparator.comparing(Documento::getTitulo))
		.forEach(System.out::println);

Documento.documentosParaTest()
		.stream()
		.sorted(Comparator.comparing(Documento::getTitulo)
				.thenComparing(Documento::getVersion))
		.forEach(System.out::println);
```
* Distinct

 Produce un stream nuevo que contiene solo elementos únicos.

* Limit

 Produce un stream con el numero especificado de elementos.

* Peek
```Java
Stream<T> peek(Consumer<? super T> action);
```