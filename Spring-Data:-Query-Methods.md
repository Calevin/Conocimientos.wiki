https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#jpa.query-methods

 Spring Data JPA ofrece varios mecanismos
* Derivadas del nombre del método (este articulo)
* @Query: Consultas JPQL/Consultas nativas SQL
* Consultas con QueryDSL
* Consultas con Query By Example
* Consultas con Criteria API 

## Query Methods
* Consultas derivadas del nombre del método
* En ocasiones, necesitamos consultas que el Repository de Spring Data no nos puede ofrecer.
* Los Query Methods proveen la posibilidad de generar consultas mediante el nombre de los métodos.
* Tienen la posibilidad de retornar Optional<T>

## Nombre
 El nombre del método debe seguir una serie de reglas para que de él se pueda derivar la consulta:

La consulta debe comenzar por
* find...By
* read...By
* query...By
* count...By
* get...By

**By** es el delimitador para definir los criterios.

## Ejemplo
* Definimos métodos en nuestro repositorio.
* Dichos métodos no necesitan implementación (se la da Spring Data).

 Query SQL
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

## Limitación de los resultados de una consulta
* First, Top ```Person findTopByOrderByAgeDesc()```
* Podemos usar Optional (Java 8) para aquellas que devuelven un solo resultado ```Optional<Person> findTopByOrderByAgeDesc()```
* Se pueden acompañar de un número ```List<Person> findTop10ByOrderByAgeDesc()```

## Convirtiendo resultados de consultas en un stream
 Spring Data permite devolver los resultados como un Stream de Java 8, para poder procesarlos después.
```java
Stream<User> readAllByFirstnameNotNull();
```

## Opciones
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

## Links
[Documentacion](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#jpa.query-methods)