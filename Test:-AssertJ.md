[AssertJ Core](https://assertj.github.io/doc/#assertj-core)
## Maven
```xml
<dependency>
  <groupId>org.assertj</groupId>
  <artifactId>assertj-core</artifactId>
  <!-- use 2.9.1 for Java 7 projects -->
  <version>3.18.1</version>
  <scope>test</scope>
</dependency>
```
## Eclipse: 
1. Go to : Window > Preferences > Java > Editor > Content Assist > Favorites > New Type 
2. Enter : org.assertj.core.api.Assertions and click OK . Check that you see org.assertj.core.api.Assertions.* in Favorites.

## Import
```java
import static org.assertj.core.api.Assertions.*;
```

## Aserciones básicas
```java
assertThat(frodo.getName()).isEqualTo("Frodo");
assertThat(frodo).isNotEqualTo(sauron)
```

## Encadenamiento de aserciones (string)
```java
assertThat(frodo.getName()).startsWith("Fro")
                           .endsWith("do")
                           .isEqualToIgnoringCase("frodo");
```

## Collections
[Iterable and array assertions](https://assertj.github.io/doc/#assertj-core-group-assertions)
```java
// fellowshipOfTheRing is a List<TolkienCharacter>
assertThat(fellowshipOfTheRing).hasSize(9)
                               .contains(frodo, sam)
                               .doesNotContain(sauron);
```
### Extracting
 Extracción de un campo
```java
assertThat(fellowshipOfTheRing).extracting(TolkienCharacter::getName)
                               .doesNotContain("Sauron", "Elrond");
```
 Extracción de múltiples valores
```java
assertThat(fellowshipOfTheRing).extracting("name", "age", "race.name")
                               .contains(tuple("Boromir", 37, "Man"),
                                         tuple("Sam", 38, "Hobbit"),
                                         tuple("Legolas", 1000, "Elf"));
```

### Filtrado
```java
assertThat(fellowshipOfTheRing).filteredOn(character -> character.getName().contains("o"))
                               .containsOnly(aragorn, frodo, legolas, boromir);
```
### Combinando filtrado y extracción
```java
assertThat(fellowshipOfTheRing).filteredOn(character -> character.getName().contains("o"))
                               .containsOnly(aragorn, frodo, legolas, boromir)
                               .extracting(character -> character.getRace().getName())
```
                               .contains("Hobbit", "Elf", "Man");