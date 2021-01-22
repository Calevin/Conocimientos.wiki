## ISTQB los 7 principios del testing 
### 1) El testing muestra la existencia de defectos, no la ausencia de los mismos 
### 2) Probar todos los escenarios posibles es imposible
 Importancia de priorizar bien
### 3) El testing temprano ahorra tiempo y dinero
 Mientras mas avanzado en el desarrollo se encuentra un error resulta mas costoso
### 4) Los defectos se agrupan 
 Los mas probable es que alrededor de un error encontrado existan mas errores
### 5) Cuidado con la paradoja del pesticida 
 Si realizamos siempre las mismas pruebas con las mismas pre-condiciones el software se hará inmune a esas pruebas
### 5) La prueba depende del contexto 
 El contexto da diferentes pre-condiciones
### 6) La ausencia de errores es una falacia
 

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

1. [Given] Se preparan los objetos que vamos a probar.
2. [When] Llamamos al método que estamos probando.
3. [Then] Comprobamos los resultados.

## Tipologías
* Dummy: Es un objeto vacío
* Test Double (Stub): Un Test Double es un duplicado de un objeto. Los Test Double mas comunes son los stubs.  El stub tiene definido una respuesta especifica para determinado parámetro en un metodo.
* Spy: Graba invocaciones,  Verificar comportamiento
* Mock: Sustituyen métodos + Graba invocaciones (combina Stubs y Spy)
* Fake:  Simula Objeto real

### Fuentes:
https://blog.softtek.com/es/testing-unitario