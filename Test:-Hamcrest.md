## Maven

```xml
<dependency>
    <groupId>org.hamcrest</groupId>
    <artifactId>hamcrest</artifactId>
    <version>2.2</version>
    <scope>test</scope>
</dependency>
```

## Ejemplo:
```java
import static org.hamcrest.MatcherAssert.assertThat; 
import static org.hamcrest.Matchers.*;

assertThat( valorEsperado equalTo ( obj.getValor() ) )
```

### Core
* anything: always matches, useful if you don’t care what the object under test is
* describedAs: decorator to adding custom failure description
* is: decorator to improve readability: see “Sugar”, below
```
assertThat(2.0, is(rta));
```
### Logical
* allOf: matches if all matchers match, short circuits (like Java &&)
* anyOf: matches if any matchers match, short circuits (like Java ||)
* not: matches if the wrapped matcher doesn’t match and vice versa

### Object
* equalTo: test object equality using Object.equals
* hasToString: test Object.toString
* instanceOf, isCompatibleType: test type
* notNullValue, nullValue: test for null
* sameInstance: test object identity

### Beans
* hasProperty: test JavaBeans properties

### Collections
* array: test an array’s elements against an array of matchers
* hasEntry, hasKey, hasValue: test a map contains an entry, key or value
* hasItem, hasItems: test a collection contains elements
* hasItemInArray: test an array contains an element

### Number
* closeTo: test floating point values are close to a given value
* greaterThan, greaterThanOrEqualTo, lessThan, lessThanOrEqualTo: test ordering

### Text
* equalToIgnoringCase: test string equality ignoring case
* equalToIgnoringWhiteSpace: test string equality ignoring differences in runs of whitespace
* containsString, endsWith, startsWith: test string matching

### Sugar
Hamcrest strives to make your tests as readable as possible. For example, the is matcher is a wrapper that doesn’t add any extra behavior to the underlying matcher. The following assertions are all equivalent:

```java
assertThat(theBiscuit, equalTo(myBiscuit)); 
assertThat(theBiscuit, is(equalTo(myBiscuit))); 
assertThat(theBiscuit, is(myBiscuit));
```


## Links
[Java Hamcrest tutorial](http://hamcrest.org/JavaHamcrest/tutorial)