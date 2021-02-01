## Specification
* Mecanismo que nos permite crear predicados reutilizables para utilizar con Criteria Query.
* Los predicados pueden ser todo lo complejos que necesitemos.
```java
public interface Specification<T> {
 Predicate toPredicate(Root<T> root
                        , CriteriaQuery query
                        , CriteriaBuilder cb);
} 
```

## JpaSpecificationExecutor
 Un repositorio que además de CrudRepository (o un derivado), extienda a JpaSpecificationExecutor, podrá ejecutar consultas con un Specification. 
```java
public Page<Producto> findByArgs(final Optional<String> nombre
    , final Optional<Float> precio, Pageable pageable) {

  Specification<Producto> specNombreProducto = new Specification<Producto>() {
  	@Override
  	public Predicate toPredicate(Root<Producto> root
                                    , CriteriaQuery<?> query
                                    , CriteriaBuilder criteriaBuilder) {
  		if (nombre.isPresent()) {
  			return criteriaBuilder.like(
                        criteriaBuilder.lower(
                            root.get("nombre")),"%" + nombre.get() + "%");
  		} else {
            // Es decir, que no filtramos nada
  			return criteriaBuilder.isTrue(criteriaBuilder.literal(true)); 
  		}
  	}
  	
  };
  
  return this.repositorio.findAll(specNombreProducto, pageable);
}
```