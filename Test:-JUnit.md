## Ejemplo
```java
	@Test
	@DisplayName("suma de 2 numeros")
	void testSumar() {
		// Arrange (preparacion)
		Calculadora calc = new Calculadora();
		
		// act (ejecutar)
		double rta = calc.sumar(1, 2);
		
		// assert (confirmacion)
		assertEquals(3, rta);
	}
```
 Ejemplo exception
```java
	@Test
	void testDividirPorCero() {
		// Arrange (preparacion)
		Calculadora calc = new Calculadora();
		
		// act (ejecutar)
		
		// assert (confirmacion)
		assertThrows(IllegalArgumentException.class, () ->calc.dividir(4, 0)); 
	}
```