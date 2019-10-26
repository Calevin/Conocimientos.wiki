### ¿Qué es?
 Representa un predicado: una función de valor booleano.
```Java
java.util.function
Interface Predicate<T>

Type Parameters:
T - the type of the input to the predicate

Functional Interface:
This is a functional interface and can therefore be used as the assignment
 target for a lambda expression or method reference.
```

### Método abstracto
```Java
boolean test(T t)
Evaluates this predicate on the given argument.

Parameters:
t - the input argument

Returns:
true if the input argument matches the predicate, otherwise false
```

### Otros métodos
* **and(Predicate<? super T> other)**

Returns a composed predicate that represents a short-circuiting logical AND of this predicate and another.

* **negate()**

 Returns a predicate that represents the logical negation of this predicate.

* **or(Predicate<? super T> other)**

 Returns a composed predicate that represents a short-circuiting logical OR of this predicate and another.

### Fuentes:
https://docs.oracle.com/javase/8/docs/api/java/util/function/Predicate.html