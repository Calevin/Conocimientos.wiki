# Hibernate: CRUD
## Requerido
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
