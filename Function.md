### ¿Qué es?
 Una interfaz Funcional que acepta un argumento y produce un resultado.
```Java
Interface Function<T,R>

Type Parameters:
T - the type of the input to the function
R - the type of the result of the function

All Known Subinterfaces:
UnaryOperator<T>

Functional Interface:
This is a functional interface and can therefore be used as the assignment 
target for a lambda expression or method reference.
```

### Método abstracto
```Java
R apply(T t)
Applies this function to the given argument.

Parameters:
t - the function argument

Returns:
the function result
```

### Otros métodos
* **compose(Function<? super V,? extends T> before)**

Returns a composed function that first applies the before function to its input, and then applies this function to the result.

### Especializaciónes:
#### Double:
* DoubleFunction<R>

 Representa una función que acepta un valor double y produce un resultado.
 Metodo abstracto: **R apply(double value)**

* DoubleToIntFunction

 Representa una función que acepta un valor double y devuelve un valor int.
 Metodo abstracto: **int applyAsInt(double value)**

* DoubleToLongFunction

 Representa una función que acepta un valor double y devuelve un valor long.
 Metodo abstracto: **long applyAsLong(double value)**

#### Integer:
* IntFunction<R>

 Representa una función que acepta un valor int y produce un resultado.
 Metodo abstracto: **R apply(int value)**

* IntToDoubleFunction
 
 Representa una función que acepta un valor int y produce un resultado double.
 Metodo abstracto: **double applyAsDouble(int value)**

* IntToLongFunction
 
 Representa una función que acepta un valor int y produce un resultado long.
 Metodo abstracto: **long applyAsLong(int value)**

### Fuentes:
https://docs.oracle.com/javase/8/docs/api/java/util/function/Function.html