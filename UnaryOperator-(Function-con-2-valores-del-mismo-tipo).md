### ¿Qué es?
 Representa una operación con un solo operador que produce un resultado del mismo tipo. Es una especialización de Fuction para el caso donde el operador y el resultado son del mismo tipo.

```Java
Interface UnaryOperator<T>

Type Parameters:
T - the type of the operand and result of the operator

All Superinterfaces:
Function<T,T>
```

### Método abstracto
```Java
static <T> UnaryOperator<T> identity()
Returns a unary operator that always returns its input argument.

Specified by:
identity in interface Function<T,T>

Type Parameters:
T - the type of the input and output of the operator

Returns:
a unary operator that always returns its input argument
```

### Otros métodos
 Hereda de Function
* andThen
* apply
* compose

### Fuentes:
https://docs.oracle.com/javase/8/docs/api/java/util/function/UnaryOperator.html