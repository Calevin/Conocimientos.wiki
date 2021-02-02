## bidireccionalidad

### JsonManagedReference
 Se coloca a nivel de atributo (que forme parte de una asociación bidireccional). Este será el lado que se serialice con normalidad.

* la propiedad anotada es parte de una asociación bidireccional
* su función es el enlace "padre" (o "reenvío").
* El tipo de valor (clase) de la propiedad debe tener una única propiedad compatible anotada con JsonBackReference.
* Se serializa/deserializa con normalidad
* Es la referencia inversa coincidente que requiere un manejo especial
```java
public class Pedido {

    @JsonManagedReference
    @OneToMany(mappedBy = "pedido", cascade = CascadeType.ALL, orphanRemoval = true)
    private Set<LineaPedido> lineas = new HashSet<>();

}
```

### JsonBackReference
 Es la anotación complementaria a la anterior. Suele anotarse sobre un bean, y no una colección. Este lado no se serializa.

* la propiedad anotada es parte de una asociación bidireccional
* su función es el enlace "hijo" (o "atrás").
* La propiedad debe ser un bean, no una colección
* No se serializa
* En la deserialización, se crea un instancia dentro de la colección JsonManagedReference 
```java

public class LineaPedido {

    @JsonBackReference
    @ManyToOne
    @JoinColumn(name = "pedido_id")
    private Pedido pedido;

} 
```