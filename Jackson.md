## bidireccionalidad

### JsonManagedReference
 Se coloca a nivel de atributo (que forme parte de una asociación bidireccional). Este será el lado que se serialice con normalidad.


```java
public class Pedido {

    @JsonManagedReference
    @OneToMany(mappedBy = "pedido", cascade = CascadeType.ALL, orphanRemoval = true)
    private Set<LineaPedido> lineas = new HashSet<>();

}
```

### JsonBackReference
 Es la anotación complementaria a la anterior. Suele anotarse sobre un bean, y no una colección. Este lado no se serializa.
```java

public class LineaPedido {

    @JsonBackReference
    @ManyToOne
    @JoinColumn(name = "pedido_id")
    private Pedido pedido;

} 
```