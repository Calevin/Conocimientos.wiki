# FetchType
 Como nos van a devolver las entidades relacionadas. Por defecto cuando van a traer Varios es Lazy

## FetchType Eager
 Devuelve todo cuando se pide.

 Por defecto en: Uno a Uno y Varios a Uno
```Java

@OneToMany(fetch=FetchType.EAGER, 

```
## FetchType Lazy
 Devuelve todo cuando se necesita, cuando se pide algo de una clase relacionada ahí va a buscar esa info

 Por defecto en: Uno a Varios y Varios a Varios 
```Java
//Estando en la clase Cliente
@OneToMany(fetch=FetchType.LAZY, mappedBy="cliente", cascade= {CascadeType.PERSIST, CascadeType.MERGE, CascadeType.DETACH, CascadeType.REFRESH})
private List<Pedido> pedidos;
```