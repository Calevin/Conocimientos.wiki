### ¿Qué es?
Una interfaz funcional es una interfaz que solo tiene un método abstracto.

**Nota:** Las interfaces pueden tener uno o muchos por defecto (con cuerpo).

### Novedades sobre interfaces en Java 8
#### Métodos por defecto
 Las interfaces permiten tener una implementación por defecto para sus métodos. Una interfaz puede tener cualquier cantidad de métodos implementados siempre y cuando sean declarados como default (Java 8).
#### Métodos por estáticos
 Las interfaces pueden tener métodos estáticos implementados (Java 8).
#### Métodos abstractos
 Las interfaces pueden tener cualquier cantidad de métodos abstractos (sin cambios en Java 8), si solo tiene un método abstracto es una Interfaz Funcional.

 Ejemplo:
```Java
@FunctionalInterface
public interface Predicate<T> {

    boolean test(T t);

    default Predicate<T> negate() {
        return (t) -> !test(t)
    }
}
```

### Uso de interfaces Funcionales en Java 8
 Permite el paso de funciones como parámetros de métodos, en realidad vamos a estar pasando un Objeto de una clase que implemente dicha interfaz, pero con el uso de lambdas o métodos referenciados vamos a poder "imitar" una sintaxis de Programación Funcional, al enviar solo la función que se debe implementar en dicha interfaz funcional.
 Podemos crear nuestras propias interfaces funcionales, pero mas alla de eso Java 8 incluye muchas implementaciones en el paquete:
```Java
 java.util.function
```

### Ejemplo
```Java
public interface Ejemplo {
 public void metodoAbstracto();

 default public void metodoDefault(){
  //Cuerpo metodo default
 }

 static public void metodoStatic(){
  //Cuerpo metodo static
 }
}

//Podemos hacer
Ejemplo e = new Ejemplo(){
 @Override
 public void metodoAbstracto(){
 //Cuerpo de la implementacion
 }

}

//Tambien podemos hacer
Ejemplo e = () -> {
//Cuerpo de la implementacion 
};

```

### Hay 4 Grandes Grupos
* [**Predicate**](https://github.com/Calevin/Conocimientos/wiki/Java:-Predicate)
```Java
Predicate<T> {
    boolean test(T t)
}
```
**Uso**: Validación de criterios. Ejemplo: parámetro del filter en stream

* [**Supplier**](https://github.com/Calevin/Conocimientos/wiki/Java:-Supplier) 
```Java
Supplier<T> {
    T get()
}
```
Uso: Creación de objetos

* [**Consumer**](https://github.com/Calevin/Conocimientos/wiki/Java:-Consumer)
```Java
Consumer<T> }
    void accept(T t)
}
```
**Uso**: Consumir métodos del parámetro. Tiene efectos secundarios. Ejemplo: parámetro de forEach de stream

* [**Function**](https://github.com/Calevin/Conocimientos/wiki/Java:-Function)
```Java
Function<T, R> {
    R apply(T t)
}
```
**Uso**: Convertir (mapear) de un valor a otro, recibe de un tipo devuelve otro (puede ser el mismo). Ejemplo: parámetro del map en stream


### Comparación Clase Anónima vs Lambda para crear una Interfaz Funcional

Pensar en la firma del método abstracto de la interfaz funcional, sin nombre
```
boolean test(T t); //Predicate
void run(); //Runnable
T get(); //Supplier
```
pasa a ser
```
(T)-> boolean  //Predicate
()-> void //Runnable
()-> T //Supplier
```

```Java
//Comparator usando clases anónimas
Comparator<String> c = new Comparator<String>(){
    public int compare(String a, String b) {
        return a.length() - b.length();
    }
}

//Comparator usando Lambdas
Comparator<String> c = (a,b) -> a.length() - b.length();
```