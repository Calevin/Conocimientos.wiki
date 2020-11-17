## Cascadas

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

### Uno a Varios
```Java
//Estando en la clase Pedido
@ManyToOne(cascade= {CascadeType.PERSIST, CascadeType.MERGE, CascadeType.DETACH, CascadeType.REFRESH})
@JoinColumn(name="id_cliente")
private Cliente cliente;

```