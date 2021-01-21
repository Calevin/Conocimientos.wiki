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