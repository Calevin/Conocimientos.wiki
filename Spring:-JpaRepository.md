# Spring: JpaRepository
```Java
public interface IUsuarioRepo extends JpaRepository<Usuario, Integer>{

 public Usuario findByNombre(String nombre)
}
```