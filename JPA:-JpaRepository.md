## Repository
* Interfaz principal de Spring Data.
* Toma una entidad y su tipo de id como argumentos.
* CrudRepository es un buen punto de partida para empezar: Operaciones CRUD, count(),  existsById 

## Uso
* Para usarlo, tan solo tenemos que extender el repositorio.
* No tenemos que implementar ningún tipo de método para tener toda la  funcionalidad de CrudRepository. 
```java
public interface EmpleadoRepository
extends CrudRepository<Empleado, Long> {
} 
```
## Funcionalidades por clase:
* CrudRepository: operaciones crud
* PagingAndSortingRepository: ANTERIOR + findAll(paginable) +  findAll(ordenable) 
* JpaRepository: ANTERIORES + deleteAllInBatch

### CrudRepository
Métodos CRUD básicos

* save(...): almacena una entidad
* saveAll(...): almacena varias entidades
* findOne(...): devuelve una entidad por su PK
* findAll(): devuelve todas las entidades en un iterable
* count(): número total de entidades
* delete(...): elimina una entidad
* exists(...): verifica si existe una entidad por su PK. 

### PagingAndSortingRepository
Añade al anterior:
* findAll(Sort sort): devuelve todos según un orden
* findAll(Pageable pageable): devuelve todos por páginas (usado en paginación de resultados). 

### JPARepository
Añade al anterior:
* findAll(), findAll(Sort sort): devuelve un List<T>
* save(...): devuelve en un List<T>.
* flush(): descarga todas las tareas pendientes a la base de datos.
* saveAndFlush(...): almacena la entidad y descarga los cambios a la base de datos.
* deleteInBatch(...): elimina un Iterable de entidades.

## Configuracion
```Java
@Configuration
@PropertySpource(PackageNames.PROPERTIES) //CONSTANTE
@EnableJpaRepositories(basePackages = PackageNames.DAOS, repositoryImplementationPostfix = "Impl")
@EnableTransactionManagement
public class PersistenceConfig () {
 //Para acceder al archivo properties
 @Autowired
 Enviroment enviroment;

 @Bean
 DataSource dataSource;

 @Bean
 EntityManagerFactorty entityManagerFactorty

 @Bean 
 PlantformTransactionManager transactionManager ;

 @Bean

```

```Java
public interface IUsuarioRepo extends JpaRepository<Usuario, Integer>{

 public Usuario findByNombre(String nombre)
}
```

## Con spring
 Spring necesita interfaces y crea las implementaciones

### Configuraciones
* DataSource: Driver
* JpaTransactionManager: Quien gestiona las transacciones
* EntityManagerFactory: Como se crean las cosas








