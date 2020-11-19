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

## @IdClass(ClaveCompuestaId.class)
 Para indicar una clave compuesta

## @Transitent
 Indica que el atributo no sea persistente

## @GeneratedValue(strategy=
 Configuracion de generacion de clave

* GeneratedType.AUTO: Elige la estrategia de forma automatica
* GeneratedType.IDENTITY: Autoincremental


## @Basic
 Distintas operaciones:
* optional: boolean, si puede ser null
* fetch: Lazy o Eager

## @Column
* name: nombre
* unique: 
* nullable
* length: longitud para String

## @Enumerated(EnumType.STRING)
 Atributos de tipo ENUM se almacena por defecto como number, se puede configurar como tipo String

## @Temporal(TemporalType.
* TemporalType.DATE: solo fecha
* TemporalType.TIMESTAMp: fecha y hora

## @Lob
 String largo

## @ElementCollection
 Se utiliza para List<>
