# Spring: JpaRepository
```Java
public interface IUsuarioRepo extends JpaRepository<Usuario, Integer>{

 public Usuario findByNombre(String nombre)
}
```

## Funcionalidades por clase:
* CrudRepository: operaciones crud
* PagingAndSortingRepository: ANTERIOR + findAll(paginable) +  findAll(ordenable) 
* JpaRepository: ANTERIORES + deleteAllInBatch