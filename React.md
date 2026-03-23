El enfoque principal de React es construir interfaces interactivas de manera **declarativa**.

## Principios de diseño de React
* **Composición**: La característica clave de React es la composición de componentes. 
* **Abstracciones comunes**: React se centra en no añadir código superfluo o demasiado específico. Solo cuando detecta que una mala práctica es ampliamente usada, interviene con soluciones dentro de su core.
* **Interoperabilidad**: React permite que sus aplicaciones se integren paulatinamente con otras herramientas existentes. Esto elimina la necesidad de reescribir la totalidad del frontend al adoptar React.
* **Estabilidad**: Las actualizaciones de React no invalidan repentinamente el conocimiento actual. Aunque evoluciona, se asegura que el cambio no genere grandes interrupciones, dándole tiempo a los desarrolladores para adaptarse.
* **Válvulas de escape**: Cuando React cambia o descontinúa funciones, lo comunica claramente, ofreciendo tiempo y guía para la transición.
* **Experiencia de desarrollo**: React prioriza soluciones declarativas, sin embargo, si no es posible, opta por imperativas. Si cualquier camino falla, se compromete a mejorar esa área en el futuro.
* **Instrumentación**: El uso de nombres descriptivos para las propiedades de su API, facilita la comprensión y mantenimiento del código.

## Responsabilidad del desarrollador que usa React
* **Planificación**: Reconocer lo que debe manejar React, como el estado, los eventos y los efectos; tal comprensión garantiza que solo escribamos descripciones precisas de cómo deseamos que funcione nuestra aplicación.
* **No configuración**: React no permite configuraciones en tiempo de ejecución que alteren su core, asegurándose así compatibilidad universal en aplicaciones y librerías.
* **Depuración**: React proporciona rastros para solucionar errores, haciendo que enfrentarse a estos sea parte del proceso de aprendizaje. El consejo esencial es leer atentamente los errores y mantenerse investigando.

### Links
[Principios de diseño](https://es.legacy.reactjs.org/docs/design-principles.html)