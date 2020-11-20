# Spring: JpaRepository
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
## Funcionalidades por clase:
* CrudRepository: operaciones crud
* PagingAndSortingRepository: ANTERIOR + findAll(paginable) +  findAll(ordenable) 
* JpaRepository: ANTERIORES + deleteAllInBatch


## Con spring
 Spring necesita interfaces y crea las implementaciones

### Configuraciones
* DataSource: Driver
* JpaTransactionManager: Quien gestiona las transacciones
* EntityManagerFactory: Como se crean las cosas








