### ¿Qué es?
 Representa una operación que acepta dos argumentos y no retorna nada. La idea es usarlo para hacer _algo_ con esos inputs. Es una especialización de [Consumer](https://github.com/Calevin/Conocimientos/wiki/Consumer)


```Java
Interface BiConsumer<T,U>

Type Parameters:
T - the type of the first argument to the operation
U - the type of the second argument to the operation
```

### Método abstracto
```Java
void accept(T t,
            U u)
Performs this operation on the given arguments.
Parameters:
t - the first input argument
u - the second input argument
```

### Otros métodos
* **andThen(BiConsumer<? super T,? super U> after)**

Returns a composed BiConsumer that performs, in sequence, this operation followed by the after operation.

### Fuentes:
https://docs.oracle.com/javase/8/docs/api/java/util/function/BiConsumer.html
