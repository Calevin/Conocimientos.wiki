## Query Methods
* En ocasiones, necesitamos consultas que el Repository de Spring Data no nos puede ofrecer.
* Los Query Methods proveen la posibilidad de generar consultas mediante el nombre de los métodos.
* Tienen la posibilidad de retornar Optional<T>

| Expresión lógica    | Expresión Spring Data
|---------------------|------------------------------------------|
| AND                 | and                                      |
| OR                  | or                                       |
| AFTER	              | After, IsAfter                           |
| BEFORE	          | Before, IsBefore                         |
| CONTAINING          | Containing, IsContaining, Contains       |
| BETWEEN	          | Between, IsBetween                       |
| ENDING_WITH         | EndingWith, IsEndingWith, EndsWith       |
| EXISTS              | Exists                                   |
| FALSE               | False, IsFalse                           |
| GREATER_THAN        | GreaterThan, IsGreaterThan               |
| GREATER_THAN_EQUALS | GreaterThanEqual, IsGreaterThanEqual     |
| IN                  | In, IsIn                                 | 
| IS                  | Is, Equals                               |
| IS_EMPTY	          | IsEmpty, Empty                           |
| IS_NOT_EMPTY        | IsNotEmpty, NotEmpty                     |
| IS_NOT_NULL         | NotNull, IsNotNull                       |
| IS_NULL             | Null, IsNull                             |
| LESS_THAN           | LessThan, IsLessThan                     |
| LESS_THAN_EQUAL     | LessThanEqual, IsLessThanEqual           |
| LIKE                | Like, IsLike                             |
| NEAR                | Near, IsNear                             |
| NOT                 | Not, IsNot                               |
| NOT_IN              | NotIn, IsNotIn                           |
| NOT_LIKE            | NotLike, IsNotLike                       |
| REGEX               | Regex, MatchesRegex, Matches             |
| STARTING_WITH       | StartingWith, IsStartingWith, StartsWith |
| TRUE                | True, IsTrue                             |
| WITHIN              | Within, IsWithin                         |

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