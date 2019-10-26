### ¿Qué es?
 Representa un predicado, una función de valor booleano, de dos argumentos.

```Java
java.util.function
Interface BiPredicate<T,U>

Type Parameters:
T - the type of the first argument to the predicate
U - the type of the second argument the predicate

Functional Interface:
This is a functional interface and can therefore be used as the assignment
 target for a lambda expression or method reference.
```

### Método abstracto
```Java
boolean test(T t,
             U u)
Evaluates this predicate on the given arguments.

Parameters:
t - the first input argument
u - the second input argument

Returns:
true if the input arguments match the predicate, otherwise false
```