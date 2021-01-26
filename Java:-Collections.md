### Remover elemento (Java 8)
```Java
Collection<String> names = new ArrayList<>();
names.add("John");
names.add("Ana");
```

#### Iterator
```Java
Iterator<String> i = names.iterator();
 
while(i.hasNext()) {
    String e = i.next();
    if (e.startsWith("A")) {
        i.remove();
    }
}
```
#### removeIf (Java 8)

```Java
names.removeIf(e -> e.startsWith("A"));
```
#### Stream y filter (crea una nueva Collection) (Java 8)
```Java
Collection<String> filteredCollection = names
  .stream()
  .filter(e -> !e.startsWith("A"))
  .collect(Collectors.toList())
```

#### Stream y Collectors.partitioningBy (crea una nueva Collection) (Java 8)
```Java
Map<Boolean, List<String>> classifiedElements = names
    .stream()
    .collect(Collectors.partitioningBy((String e) -> 
      !e.startsWith("A")));
 
String matching = String.join(",",
  classifiedElements.get(true));
String nonMatching = String.join(",",
  classifiedElements.get(false));
```
 Este método retorna un Map con 2 valores (true o false) y asociado a cada valor una lista con los elementos filtrados.

### Links
 https://www.baeldung.com/java-collection-remove-elements

[Getting Started with Java Collections Framework](https://levelup.gitconnected.com/getting-started-with-java-collections-framework-783bb4961443)