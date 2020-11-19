# Annotations
```Java
import javax.persistence.*
```
## @Entity
 Se declara que es una entidad (objeto de persistencia). Representa una tabla, los atributos representan las columnas de la tabla.

 Requerimientos:

* Debe tener la anotacion @Entity (javax.persistence.Entity)
* La clase debe ser public
* Debe tener un constructor publico sin parametros (puede tener mas)
* Debe tener una clave primaria marcada como @Id (getters y setters opcionales)
* Recomendado: implementar hashCode y equals
