### Clases:
* **Pattern:** Representa la expresión regular (compilada). No tiene constructor se crea al invocar el método **_compile_**, que recibe una expresión regular como argumento.

```java
Pattern p = Pattern.compile(“ab”)
```
* **Matcher:** Interpreta el patrón y realiza operaciones contra un input String. Tampoco tiene constructor, se obtiene invocando el método **_matcher_** desde un Pattern.
```java
Matcher m = p.matcher(“abaaaba”);

while (m.find()) {
    System.out.print(m.start() + " - ");
}

//Salida: 0 - 4
```

### Metacaracteres 

| Metacaracter  | Filtra        |
|:--:|-------------:|
| \d | Un digito |
| \s | Un espacio en blanco |
| \w | Un caracter (letras, digitos, o guion bajo) |
| .  | cualquier carácter en dicha posición |

### Cuantificadores
 
| Cuantificador | Ocurrencias | Ejemplo|
|:--:|:----------------|:---------------------------------:|
| +  | uno o más       | \d+: Buscar uno o mas digitos     |
| ?  | cero o más      | \s?: Buscar cero o mas espacios   |
| *  | Antes del final | *xx: Termine en "xx"              |


Ejemplo: 
* \d+: Buscar uno o mas digitos

### Fuentes:

https://experto.dev/introduccion-usando-pattern-y-matcher/

https://www.baeldung.com/regular-expressions-java

https://www.baeldung.com/java-date-regular-expressions