# JPA: Paginado
### Info
 Se pueden definir los metodos de los repositories con un atributo de tipo Pageable para que tenga paginacion.
```Java
 PageRequest(int page, int size);
```
### Ejemplo
```Java
repository.findByIdGreaterThan(90, PageRequest(1, 5));
repository.count();
```