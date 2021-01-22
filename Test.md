## ISTQB los 7 principios del testing 
1. **El testing muestra la existencia de defectos, no la ausencia de los mismos**
2. **Probar todos los escenarios posibles es imposible**: Importancia de priorizar bien
3. **El testing temprano ahorra tiempo y dinero**: Mientras mas avanzado en el desarrollo se encuentra un error resulta mas costoso
4. **Los defectos se agrupan**: Los mas probable es que alrededor de un error encontrado existan mas errores
5. **Cuidado con la paradoja del pesticida** Si realizamos siempre las mismas pruebas con las mismas pre-condiciones el software se hará inmune a esas pruebas
6. **La prueba depende del contexto** El contexto da diferentes pre-condiciones
7. **La ausencia de errores es una falacia**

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

## FUNCIONALES
* Lo que el sistema hace
* La funcionalidad pueden estar descrita en:
1. Requerimientos
2. Especificaciones funcionales
3. Casos de uso
4. No estar documentadas
* Pruebas de Caja Negra
* Pruebas de Seguridad 
Ejemplos: unitarias, de integracion, de sistemas...

## NO FUNCIONALES
* Cómo responde el sistema
* Estrés, Escalabilidad, Carga, …
* Pueden hacer referencia a estándares de calidad, ISO 9126.
* Consideran el “comportamiento externo” del sistema
Ejemplos: de Rendimiento, de Carga, de Estres, de Volumen, de Seguridad, de Compatibilidad, de Usabilidad...
## REGRESIVAS (despues de un cambio)
* Funcionales/No funcionales
* Retesting
* Otros componentes
* Certeza de los componentes afectados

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

## Test Unitarios
* Test que prueba la unidad más básica de código 
* Es la prueba que se realiza sobre la unidad más básica de nuestro código, métodos, funciones, clases, interfaces,...
* Las pruebas unitarias son el método por el cual validamos que cada unidad desarrollada está lista para uso.

### Objetivo
Los test unitarios validan el correcto funcionamiento de la unidad más pequeña de código que utiliza nuestro software, por lo tanto lo que estamos consiguiendo es asegurar que para un conjunto de valores de entrada, nuestra función, método o clase devuelve el valor esperado.

### Ventajas
* Los defectos aparecen temprano
* Ayudan a mantener el código 
* Reduce el coste de solución
* Facilita la tarea de depuración
### Desventajas
* Los despliegues son mas costosos y mas lentos sin crecen desmedidamente

## Test de Integración 
Un test de integración es aquel que combinando diferentes módulos prueba la comunicación entre ellos. Por ejemplo, comunicaciones: 
* Interfaz -> BBDD
* Interfaz -> API
* Interfaz -> Interfaz

Como estos sistemas ya tienen sus pruebas unitarias pasadas, los fallos suelen evidenciar **fallos en la comunicación** entre los mismos.

Normalmente cada equipo, o cada miembro de un equipo, desarrolla una parte del software. Por lo que, deben acordar, por ejemplo el paso de parámetros, o si tenemos que trabajar con una API de terceros, tendremos que seguir lo acordado en el juego de petición respuesta. 

Uno de los métodos utilizados es el de pruebas de caja negra, caja blanca o caja gris, entre otras, las cuales se detallaran más adelante.

### Estrategias posibles
* Big Bang: Desplegar todos los sistemas a la vez
* Top Down: De arriba hacia abajo
* Bottom Up: De arriba hacia abajo
* Hybrida: Entre las 2 anteriores

## Pruebas de Sistema 
* Prueba un software totalmente integrado
* Las pruebas de sistema implican las pruebas del sistema al completo, desde que una acción es activada en el producto hasta que acaba.
* De esta manera con todos los elementos integrados comprobaremos si el sistema al completo funciona como se espera o no. 

### Ventajas
* No es necesario tener ningún conocimiento de cómo se ha desarrollado el código.
* Reduce los errores post-despliegue
* Valoración de la experiencia de usuario
* Multidisciplinar ( de seguridad, de carga, de infraestructura)
* Testing de navegación (Exploratory Testing)
* Entornos para reproducir incidencias
* Probamos Arquitectura y Requisitos 

### Consejos
* Todas las pruebas diseñadas deben ser ajecutadas
* No podemos llegar al siguiente entorno con errores de prioridad alta abiertos
* No podemos avanzar con problemas de seguridad
* La solución de los errores de prioridad media/baja deben ser acordados con el cliente
* Generar informe de pruebas  
* Crear Test Plan (Entregable para el cliente)
* Crear los casos de prueba de sistema
* Crea scripts
* Prepara los datos de las pruebas
* Reprueba: Después de un cambio no solo probar lo que se cambio, probar TODO

## Pruebas de Aceptación
 Son las pruebas que se realizan sobre el producto final, si no en el entorno final, en uno prácticamente igual

 Esta es la fase en la que el cliente decide el GO/NO GO del producto a un entorno productivo. Es el último paso para finalizar la entrega el producto al cliente.

Normalmente son pruebas ya realizadas en los sistem test (Un subconjunto) pero realizadas por otras personas

### Objetivos:
* Ganar confianza en el producto
* Conseguir el OK para el paso a producción
* Conseguir la aceptación del cliente de que lo que se ha diseñado y aprobado en las fases anteriores es realmente lo que el cliente pedía
* Asegurar que el producto sigue los estándares de mercado (Lo pruebas diferentes perfiles)
* Comparar el producto con otros similares del mercado 

### Tipos de pruebas de Aceptación
* UAT (User Acceptance Testing): Prueba el producto en termino de requisitos
* BAT (Business Acceptance Testing): Evaluar el producto en termino de negocios según la visión del cliente 
* CAT (Contract Acceptance Testing): Un contrato que debe cumplirse una vez el producto es entregado
* RAT (Regulations/Compliance Acceptance Testing): Evalúa el producto en el ámbito legal del país donde será desplegado
* OAT (Operational Acceptance Testing): Como se debe comportar el sistemas para recuperarse de una caida, etc...
* Beta Testing

## Caja blanca vs Caja negra
| Caja blanca             | Caja negra             |
| ------------------------------------------------------|----------------------------------|
| Centradas en el funcionamiento del código             | Centradas en las funcionalidades |
| Es necesario conocimiento sobre el código             | Abstracción del código            |
| No facilitan la comunicación de pruebas entre módulos | Si facilitan la comunicación de pruebas entre módulos |



### Fuentes:
https://blog.softtek.com/es/testing-unitario