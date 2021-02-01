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
* En nuestro modelo, usamos @JsonView sobre los diferentes atributos
* Definimos, para cada uno, en qué vista o vistas lo vamos a querer obtener.
```java
public class ProductoDTO {
 @JsonView(ProductoViews.Dto.class) 
 private String imagen;

 @JsonView(ProductoViews.DtoConPrecio.class)
 private float precio;
} 
```
* Es posible tener atributos que no tengan ningún @JsonView asociado (Estos atributos se obtendrán siempre).
* Anotamos a nivel de método, con la vista que queremos obtener
```java
 @JsonView(ProductoViews.DtoConPrecio.class)
 @GetMapping(value = "/producto")
 public ResponseEntity<?> buscarProductosPorVarios(...) {
```
* También añadimos en application.properties
```
spring.jackson.mapper.default-view-inclusion=true 
```

## ¿Cuándo utilizarlo? 
* Diferentes métodos en el controlador devuelven diferentes vistas de una misma clase (Maestro/Detalle)
* En función del ROL del usuario que hace la petición, queremosdevolver más o menos campos.

 Por ejemplo: Información de los empleados de una empresa)
* ROL USER: información básica
* ROL ADMIN: información más completa
* ROL HR: información sobre salario, cotizaciones, ... 

### Links
https://spring.io/blog/2014/12/02/latest-jackson-integration-improvements-in-spring