### Novedades

* **[Interfaz Funcional](https://github.com/Calevin/Conocimientos/wiki/Java:-Interfaz-Funcional)**

* **[Expresión Lambda](https://github.com/Calevin/Conocimientos/wiki/Java:-Expresi%C3%B3n-Lambda)**

* **[Métodos Referenciados](https://github.com/Calevin/Conocimientos/wiki/Java:-M%C3%A9todos-Referenciados)**

* **Métodos por defecto en Interfaces**

 Ahora se pueden definir implementaciones predeterminadas para los métodos, usando la palabra clave default.

 Por ejemplo, se agregó el método forEach a la interfaz java.lang.Iterable:
```Java
public default void forEach(Consumer<? super T> action) {
    Objects.requireNonNull(action);
    for (T t : this) {
        action.accept(t);
    }
}
``` 

* **[Streams](https://github.com/Calevin/Conocimientos/wiki/Java:-Streams)**

* **[Optional](https://github.com/Calevin/Conocimientos/wiki/Java:-Optional)**

* **[API Date & Time](https://github.com/Calevin/Conocimientos/wiki/Java:-API-Date-&-Time)**