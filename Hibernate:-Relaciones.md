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

//...
int detalleClienteID = 1;
DetallesCliente detallesClienteAeliminar = session.get(DetallesCliente .class, detalleClienteID );

session.delete(detallesClienteAeliminar);

```