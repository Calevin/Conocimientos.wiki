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