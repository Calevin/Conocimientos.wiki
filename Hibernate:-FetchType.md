# FetchType
 Como nos van a devolver las entidades relacionadas

## FetchType Eager
 Devuelve todo cuando se pide
```Java

@OneToMany(fetch=FetchType.EAGER, 

```
## FetchType Lazy
 Devuelve todo cuando se necesita, cuando se pide algo de una clase relacionada ahí va a buscar esa info
```Java
//Estando en la clase Cliente
@OneToMany(fetch=FetchType.LAZY, mappedBy="cliente", cascade= {CascadeType.PERSIST, CascadeType.MERGE, CascadeType.DETACH, CascadeType.REFRESH})
private List<Pedido> pedidos;
```