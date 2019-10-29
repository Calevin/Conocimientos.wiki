### Características

* Las operaciones intermedias siempre retornan otro Stream.
* Son encoladas hasta que una operación terminal sea invocada (son Lazy)
* Pueden ser sin estado o con estado.

### Tipos
 *siempre retornan otro Stream*, son encoladas hasta que una operación terminal sea invocada (son Lazy). Pueden ser sin estado o con estado.

* Filter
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