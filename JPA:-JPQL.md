## JPQL
### Diferencia con SQL
 Maneja entidades en lugar de tablas , y atributos en lugar de columnas
### Ejemplos:
```SQL
//Todos los clientes
SELECT c FROM Cliente c
//lista de DNIs de clientes
SELECT c.dni FROM Cliente c
```
### @Query
```Java
//el ? es el indice de los parametros
@Query("SELECT u.id FROM otratabla u WHERE u.id > ?1 and u.id <?2")
List <Integer> findIdByIdBetween(int inicial, int final)
```
Permite SQL

```Java
@Query(value="SELECT 1+1 FROM DUAL", nativeQuery=true)
int unoMasuno()
```

### @Modifying
 Para consultas que van a modificar la base (borrados)
```Java
@Modifying
@Query(value="DELETE FROM otratabla u WHERE u.nick = ?1")
void deleteByNickQuery(String nick)
```