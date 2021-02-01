Jackson 2 + Spring nos proporcionan un mecanismo para seleccionar qué campos de un objeto serán transformados a JSON.

Este mecanismo permite tener, para un solo objeto Java diferentes representaciones en JSON. Muy cómodo para diferenciar 2 vistas para un objeto:
* Conjunto de datos para un listado
* Vista de detalle. 

## ¿Cómo funciona?
* Definimos una clase que tendrá dentro varias interfaces.
* Serán las diferentes vistas que tendremos para una clase/entidad
* Las interfaces pueden heredar unas de otras
```java
public class ProductoViews {
 public interface Dto { }
 public interface DtoConPrecio extends Dto { }
}
```