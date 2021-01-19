## Query Methods
* En ocasiones, necesitamos consultas que el Repository de Spring Data no nos puede ofrecer.
* Los Query Methods proveen la posibilidad de generar consultas mediante el nombre de los métodos.
* Tienen la posibilidad de retornar Optional<T>

 Query
```sql
SELECT *
FROM productos
WHERE id_categoria = ?
ORDER BY nombre ASC;
```
 Query Methods
```java
findByIdCategoriaOrderByNombreAsc(int idCategoria);
```

## Links
[Documentacion](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#jpa.query-methods)