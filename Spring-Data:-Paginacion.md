 Los repositorios nos ofrecen la posibilidad de realizar consultas paginadas.

 JpaRepository<T,ID> extiende a PagingAndSortingRepository<T,ID>, que tiene capacidades de paginación:

* Tenemos disponible el método: **Page<T> findAll(Pageable pageable)**.
* Todas nuestras consultas pueden ser del tipo **Page<T> findByAlgo(Algo algo, Pageable pageable)**.

## Pageable
 Elemento de entrada en una consulta paginada.

 Interfaz con la información necesaria para extraer una página (un subconjunto) de resultados.

 Métodos
* int getPageNumber() //número de la página
* int getPageSize() // tamaño de página
* Sort getSort() // parámetros para ordenar

## Page<T>
* Resultado en una consulta paginada.
* Se trata de una sublista de una lista de objetos.
* Tiene además información sobre la posición en la lista completa.
* Extiende a la interfaz Slice<T>

### Métodos
* List<T> getContent() // elementos en la página
* int getTotalPages() // nº total de páginas
* int getTotalElements() // nº total de elementos
* int getNumber() // nº de página actual
* int getSize() // tamaño de página actual
* int getNumberOfElements() // nº de elementos en la página 