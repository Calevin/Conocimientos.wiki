# Hibernate: CRUD
## Sesion
 Usar la interface SessionFactory  y la clase Session
* SessionFactory: Leer el archivo de conf y crea los objetos de Session
* Session: Conecta con la BBDD, permite operaciones CRUD
```Java
import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.hibernate.cfg.Configuration;

SessionFactory factory = new Configuration()
    .configure("hibernate.cfg.xml")
    .addAnnotatedClasess(Cliente.class)
    .buildSessionFactory();

Session session = factory.openSession();

session.beginTransaction();
//OPERACIONES
session.getTransaction().commit();
session.close();
```

## Alta
```Java
Cliente cliente = new Cliente(1, "test");

session.save(cliente);
```

## PK
 Tipos:

* Auto = Automático depende de la base
* Identity = Autoincremental
* Sequence = Usa una secuencia de la base 
* Table = Usa una secuencia de una tabla oculta
```Java
@Id
@GeneratedValue(strategy=GenerationType.IDENTITY)
@Column(name="id_cliente")
private int id;
```
## UPDATE
```Java
Cliente cliente = new Cliente(1, "test");

Session session = factory.openSession();

session.beginTransaction();

int clienteID = 1;

Cliente clienteAmodificar = session.get(Cliente.class, clienteID );

clienteAmodificar.setCampo("nuevo valor");

session.getTransaction().commit();
session.close();
```

## DELETE
```Java
Cliente cliente = new Cliente(1, "test");

Session session = factory.openSession();

session.beginTransaction();

int clienteID = 1;


Cliente clienteAeliminar = session.get(Cliente.class, clienteID );
//SI NO ENCUENTRA EL CLIENTE EL GET DEVUELVE NULL
if(clienteAeliminar ) {
    session.delete(clienteAeliminar);
}

session.getTransaction().commit();
session.close();
```