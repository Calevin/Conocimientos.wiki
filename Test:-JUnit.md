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