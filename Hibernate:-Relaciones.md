## Cascadas

## Relaciones
### Uno a Uno
 Es uni o bi direccional dependiendo si la relación esta en una sola de las clases o en ambas...

```Java
//Estando en la clase Cliente
@OneToOne(cascade=CascadeType.ALL)
@JoinColumn(name="id")
private DetallesCliente detallesCliente;
```
