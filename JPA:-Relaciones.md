## Tipos de Cascadas
* CascadeType.PERSIST: Cascada de tipo persistencia (create) ,  asociada a operaciones de persistencia de la entidad, método persist().
* CascadeType.MERGE: Cascada de tipo merge, método asociado merge().
* CascadeType.REMOVE: Cascada de tipo remove, método asociado delete().
* CascadeType.REFRESH: Cascada de tipo refresh,  método ascociado, refresh().
* CascadeType.Detach: Cascada de tipo detach, asociada al método detach().
* CascadeType.All: Cascada asociada con todos los métodos arriba descriptos, también se encuentran el método save-update, lock,  etc.

## Relaciones
### Uno a Uno

```Java
//Estando en la clase Cliente
@OneToOne(cascade=CascadeType.ALL)
@JoinColumn(name="id_detalle")
private DetallesCliente detallesCliente;
```
 Para una relacion bi-direccional la otra clase deberia tener:
```Java
//Estando en la clase DetallesCliente
@OneToOne(mappedBy="detallesCliente")
private Cliente cliente;

// Lo siguiente puede ser problematico si es un 1 a 1 con FK
int detalleClienteID = 1;
DetallesCliente detallesClienteAeliminar = session.get(DetallesCliente .class, detalleClienteID );

session.delete(detallesClienteAeliminar);

```
### Uno a Uno Embebido
 Tengo 2 clases java relacionadas 1 a 1 , las 2 terminan en una sola tabla
```Java
@Embeddable
public class embebida {

```

### Uno a Varios
```Java
//Estando en la clase Pedido
@ManyToOne(cascade= {CascadeType.PERSIST, CascadeType.MERGE, CascadeType.DETACH, CascadeType.REFRESH})
@JoinColumn(name="id_cliente")
private Cliente cliente;


//Estando en la clase Cliente
@OneToMany(mappedBy="cliente", cascade= {CascadeType.PERSIST, CascadeType.MERGE, CascadeType.DETACH, CascadeType.REFRESH})
private List<Pedido> pedidos;
```

### Links
https://java-white-box.blogspot.com/2015/05/hibernate-que-es-la-persistencia.html