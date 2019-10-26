### ¿Qué es?
 Una interfaz Funcional que acepta dos argumentos y produce un resultado.
```Java
java.util.function
Interface BiFunction<T,U,R>

Type Parameters:
T - the type of the first argument to the function
U - the type of the second argument to the function
R - the type of the result of the function

All Known Subinterfaces:
BinaryOperator<T>

Functional Interface:
This is a functional interface and can therefore be used as the assignment
 target for a lambda expression or method reference.
```
### Método abstracto
```Java
R apply(T t, U u)
Applies this function to the given arguments.

Parameters:
t - the first function argument
u - the second function argument

Returns:
the function result
```

### Otros métodos
* **andThen(Function<? super R,? extends V> after)**
 Returns a composed function that first applies this function to its input, and then applies the after function to the result.

### Fuentes:
https://docs.oracle.com/javase/8/docs/api/java/util/function/BiFunction.html