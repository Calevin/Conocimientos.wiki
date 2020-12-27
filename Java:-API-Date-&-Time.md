## Nuevo API de fechas
 Prácticamente todo lo que expone el API es inmutable, para evitar las confusiones que presente el API actual.

 La integración con el API actual de fechas es muy simple a partir de nuevos métodos:
```Java
Date.toInstant()
Date.from(Instant)
Calendar.toInstant()
```
Las nuevas clases más importantes:

### **Instant**

 Es, básicamente, un timestamp numérico. Es una clase útil para realizar logs y usar para frameworks de persistencia.

### **LocalDate**

 Sirve para almacenar una fecha sin hora. Por ejemplo, un cumpleaños como "16-12-1979".
```Java
int anio = 2020;
int dia = 15;

LocalDate fecha = LocalDate.of(anio, Month.NOVEMBER, dia);
```
### **LocalTime**

 Sirve para almacenar una hora sin fecha. Por ejemplo, un horario de apertura a las "9:30".
```Java
int hora = 12;
int minutos = 30;

LocalTime hora = LocalTime.of(hora, minutos);
```

### **LocalDateTime**
 
 Sirve para almacenar una fecha con hora. Por ejemplo, puede almacenar "1979-12-16T12:30".
```Java

// Se compone de un LocalDate + un LocalTime
LocalDateTime fechaHora = LocalDateTime.of(fecha, hora);

```

### **ZonedDateTime**

 Almacena hora y fecha con información de uso horario.

### Ejemplos:
```Java
//imprimir la fecha actual
LocalDate date = LocalDate.now();
System.out.printf("%s-%s-%s",date.getYear(), date.getMonthValue(), date.getDayOfMonth());
 
//vamos a sumar 5 horas
LocalTime time = LocalTime.now();
LocalTime newTime;
newTime = time.plus(5, HOURS);
 
// o también
newTime = time.plusHours(5);
 
// o también
Period p = Period.of(5, HOURS);
newTime = time.plus(p);
```

### Fuentes:
https://javadocs.techempower.com/jdk18/api/java/time/package-summary.html

https://dzone.com/articles/introducing-new-date-and-time

https://www.baeldung.com/java-period-duration
