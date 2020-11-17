## Relaciones
### Uno a Uno
```Java
@OneToOne(cascade=CascadeType.ALL)
@JoinColumn(name="id")
private DetallesCliente detallesCliente;
```
