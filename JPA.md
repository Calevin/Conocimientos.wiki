## JPA
* Java Persistence API
* Desde Java se propone un API estándar para tratar la persistencia de datos.
* Java no ofrece ninguna implementación concreta.
* La mayoría de ORMs comerciales, sí lo hacen
* Una facilidad para especificar cómo nuestros objetos Java se relaciona con el esquema de una base de datos
* Una api sencillo para realizar las operaciones CRUD
* Un lenguaje y un API para realizar consultas sobre los datos (JPQL).
* Elementos de optimización (actualización de entidades, captura de asociaciones, caché, …)

### Entidad
* Clase (pojo) Java con @Entity
* Debe tener (al menos) un atributo que lo identifique (concepto de PK de bases de datos) con @Id. Anotación sobre propiedad o método getter.
* También se trasladarán a la base de datos como columnas el resto de propiedades que tenga la clase.

```java
@Entity
public class Producto {
    @Id @GeneratedValue
    private Long Id;
    private String nombre;
    private String descripcion;
    private float pvp;
    //… resto de métodos y atributos
} 
```

### Control de nombres
* @Entity se mapea con una tabla que se llame igual que la clase.
* Con un @Table adicional, podemos cambiar el nombre.
```java
@Entity
@Table(name=”PROD”)
public class Producto {
    //… resto de métodos y atributos
} 
```
* Los atributos también se mapean con su nombre
* Con un @Column, podemos cambiar el nombre.
```java 
@Entity
@Table(name=”PROD”)
public class Producto {

    @Column(name=”prod_nombre”)
    private String nombre;
    //… resto de métodos y atributos
} 
```

## Anotación @Column
 Además @Column nos permite definir otras propiedades:
* Nullable: si permite almacenar nulos
* Name: nombre de la columna en la BD
* Insertable, updatable: define si la entidad puede ser o no insertable o actualizable.
* Length: tamaño que tendrá el campo en la BD.

## Elección del identificador (clave primaria)

 Es habitual utilizar campos artificiales, con el mismo nombre (id) y de tipo entero (long).

 JPA se puede encargar de generarlo: (@GeneratedValue).

* AUTO: Hibernate escoge la mejor estrategia para el SGBD elegido.
* SEQUENCE: se utiliza una secuencia
* IDENTITY: se utiliza un campo autonumérico
* TABLE: se utiliza una tabla extra especial. 

## Mapeo de valores: Tipos de datos: 

* Tipos básicos
* Envoltorios de tipos básicos (Long, Double, …)
* String, BigInteger, BigDecimal, java.util.Date, java.util.Calendar, java.sql.Date, java.sql .Time, java.sql.Timestamp, byte[], Byte[], char[], o Character[]
* java.io.Serializable (representación en bytes)*
* @Embeddable El resto de tipos de datos generarán por defecto un error.

## Mapeo de valores: Asociaciones
 JPA nos permite asociar dos entidades.

 Debemos conocer la multiplicidad de dicha asociación:
* @ManyToOne: muchos a uno
* @OneToMany: uno a muchos
* @ManyToMany: muchos a muchos
* @OneToOne: uno a uno. 
```java 
@Entity
public class Producto {
    @Id @GeneratedValue
    private Long Id;

    //… resto de atributos
    
    @ManyToOne
    private Categoria categoria;
} 
```