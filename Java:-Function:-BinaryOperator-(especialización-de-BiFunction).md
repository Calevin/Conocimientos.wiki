### ¿Qué es?
 Representa una operación con dos operadores (BiFunction) del mismo tipo, que producen un resultado también del mismo tipo. Es una especialización de [BiFunction](https://github.com/Calevin/Conocimientos/wiki/BiFunction)

```Java
Interface BinaryOperator<T>
Type Parameters:
T - the type of the operands and result of the operator
All Superinterfaces:
BiFunction<T,T,T>
```

### Método abstracto
```Java
//Method inherited from interface java.util.function.BiFunction
R apply(T t,
        U u)
Applies this function to the given arguments.
Parameters:
t - the first function argument
u - the second function argument
Returns:
the function result
```

### Otros métodos
 Hereda el método
* andThen

Tiene los métodos static:

* **maxBy(Comparator<? super T> comparator)**
 Usa la especificación de Comparator para devolver el mayor de ambos operadores

* **minBy(Comparator<? super T> comparator)**
 Usa la especificación de Comparator para devolver el menor de ambos operadores
 
### Fuentes:
https://docs.oracle.com/javase/8/docs/api/java/util/function/BinaryOperator.html