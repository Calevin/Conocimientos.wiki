 Los repositorios nos ofrecen la posibilidad de realizar consultas paginadas.

 JpaRepository<T,ID> extiende a PagingAndSortingRepository<T,ID>, que tiene capacidades de paginación:

* Tenemos disponible el método: **Page<T> findAll(Pageable pageable)**.
* Todas nuestras consultas pueden ser del tipo **Page<T> findByAlgo(Algo algo, Pageable pageable)**.