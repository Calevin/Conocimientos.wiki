## Cascadas

## Relaciones
### Uno a Uno
```Java
//Estando en la clase Cliente
@OneToOne(cascade=CascadeType.ALL)
@JoinColumn(name="id")
private DetallesCliente detallesCliente;
```
