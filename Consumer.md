### ¿Qué es?
 Representa una operación que acepta un solo argumento y no retorna nada. La idea es usarlo para hacer _algo_ con ese input.

```Java
java.util.function
Interface Consumer<T>

Type Parameters:
T - the type of the input to the operation

All Known Subinterfaces:
Stream.Builder<T>

Functional Interface:
This is a functional interface and can therefore be used as the assignment
 target for a lambda expression or method reference.
```

### Método abstracto
```Java
void accept(T t)
Performs this operation on the given argument.
Parameters:
t - the input argument
```

### Otros métodos
* **andThen(Consumer<? super T> after)**

 Returns a composed Consumer that performs, in sequence, this operation followed by the after operation.

### Fuentes:
https://docs.oracle.com/javase/8/docs/api/java/util/function/Consumer.html
