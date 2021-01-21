
## Ejemplo
```java
@Test public void
lotto_resource_returns_200_with_expected_id_and_winners() {

    when().
            get("/lotto/{id}", 5).
    then().
            statusCode(200).
            body("lotto.lottoId", equalTo(5),
                 "lotto.winners.winnerId", hasItems(23, 54));

}
```
## Maven
```xml
<dependency>
      <groupId>io.rest-assured</groupId>
      <artifactId>rest-assured</artifactId>
      <version>4.3.3</version>
      <scope>test</scope>
</dependency>
```
## Static imports
```java
io.restassured.RestAssured.*
io.restassured.matcher.RestAssuredMatchers.*
org.hamcrest.Matchers.*
```

## Links
[REST Assured](https://rest-assured.io/)

[Usage Guide](https://github.com/rest-assured/rest-assured/wiki/Usage)

[Prueba tus API REST con Rest Assured](https://www.adictosaltrabajo.com/2017/05/11/prueba-tus-api-rest-con-rest-assured/)