### ¿Qué es?
 Para que una interfaz sea funcional debe cumplir con un solo requisito: Solo debe tener un método abstracto.

### Novedades sobre interfaces en Java 8
#### Métodos por defecto
 Las interfaces permiten tener una implementación por defecto para sus métodos. Una interfaz puede tener cualquier cantidad de métodos implementados siempre y cuando sean declarados como default (Java 8).
#### Métodos por estáticos
 Las interfaces pueden tener métodos estáticos implementados (Java 8).
#### Métodos abstractos
 Las interfaces pueden tener cualquier cantidad de métodos abstractos (sin cambios en Java 8), si solo tiene un método abstracto es una Interfaz Funcional.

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
