## Tipos y beneficios de los tests
### Beneficios
* Comprobar los requerimientos de nuestra aplicación.
* Documentación y ejemplos de nuestras clases.
* Mediante Test Driven Development (TDD) nos puede ayudar en el diseño de clases.
* Confianza al desarrollar.
* Confianza para refactorizar nuestro código.
* Es una habilidad que se solicita cada vez más en el mercado.

 Existen test automáticos y manuales, los automáticos van a requerir tiempo de desarrollo y algunas veces no serán tan viables, pero de ser posible siempre trata de hacer test automáticos ya que:

* Son más rápidos.
* Son más fiables.
* Son incrementales.

### Tipos de test
* Unitario: realizan pruebas a una función o clase muy concreta de nuestro proyecto.
* Integración: prueban cómo se conectan diferentes componentes de nuestro proyecto.
* Funcionales: prueban una funcionalidad de nuestro proyecto, pueden involucrarse varias clases.
* Inicio a fin: prueba todo un proceso del proyecto.
* Estrés: útil para probar si nuestra aplicación puede soportar grandes cantidades de procesos y peticiones a la vez.

## Partes de un test

1. Se preparan los objetos que vamos a probar.
2. Llamamos al método que estamos probando.
3. Comprobamos los resultados.

```java
	@Test
	void testSumar() {
		// Arrange (preparacion)
		Calculadora calc = new Calculadora();
		
		// act (ejecutar)
		double rta = calc.sumar(1, 2);
		
		// assert (confirmacion)
		assertEquals(3, rta);
	}
```

Podemos reducir la cantidad de código moviendo las partes comunes de preparación a una función que se ejecute antes de cada prueba.
Con @Before le indicamos a JUnit la función que debe ejecutar antes de cada prueba.

## Test Double (Stub)
 Un Test Double es un duplicado de un objeto. Los Test Double mas comunes son los stubs.
 El stub tiene definido una respuesta especifica para determinado parámetro en un metodo.


### Fuentes:
https://blog.softtek.com/es/testing-unitario