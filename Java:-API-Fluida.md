### Caracteristicas
* El usuario de la API puede entenderla fácilmente.
* La API puede realizar una serie de acciones para finalizar una tarea. En Java podemos hacerlo con encadenamiento de métodos.
* El nombre de cada método debe ser terminología especifica del dominio.
* La API debe ser lo suficientemente sugerente como para guiar a los usuarios de la misma en que hacer a continuación y que posibles operaciones pueden realizar en un momento determinado.

### ¿Qué son las fluid interface?
  Son interfaces o clases que cuando invocamos a un método concreto nos devuelve el mismo objeto modificado. De tal forma que podemos volver a solicitar otro método del mismo objeto y  encadenar más operaciones.

### Ejemplo: StringBuilder
```Java
StringBuilder cadena = new StringBuilder("Xuno");
cadena.delete(0, 1).append(" tres").insert(3, " dos");
System.out.println("Mensaje: " + cadena);
//uno dos tres
```

### Ejemplo: LocalDateTime
```Java
LocalDateTime fecha = 
    LocalDateTime
    .now()
    .withDayOfMonth(1)
    .withYear(2014)
    .plusWeeks(5)
    .minus(3, ChronoUnit.HOURS);

System.out.println(fecha);
```

### Fuentes:
https://dzone.com/articles/java-fluent-api-design

https://dzone.com/articles/the-java-8-api-design-principles?fromrel=true

https://www.arquitecturajava.com/java-fluent-interface-y-properties/

https://www.wikiwand.com/en/Fluent_interface#/Java

https://www.infoq.com/articles/internal-dsls-java/

https://www.oreilly.com/library/view/java-8-pocket/9781491901083/apa.html