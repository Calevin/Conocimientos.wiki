### ¿Qué es?
 Representa un predicado: una función de valor booleano.
```Java
Interface Predicate<T>

Type Parameters:
T - the type of the input to the predicate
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

### Especializaciónes:
#### Integer:
* **IntPredicate**
 Representa un predicado de un argumento de tipo int.

#### Double:
* **DoublePredicate**
 Representa un predicado de un argumento de tipo double.

#### Long:
* **LongPredicate**
 Representa un predicado de un argumento de tipo long.

### Fuentes:
https://docs.oracle.com/javase/8/docs/api/java/util/function/Predicate.html