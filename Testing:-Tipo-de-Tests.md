## Test de aceptación
Simulan ser un cliente de nuestra aplicación. Entrarán en juego todas las implementaciones reales para comprobar que todo el flujo y la integración con la infraestructura se producen satisfactoriamente.

## Test unitarios
Los test unitarios son los que usaremos para comprobar que la lógica de negocio de nuestros casos de uso (capa de aplicación) y modelos o servicios de dominio se comportan como esperamos. El objetivo de estos tests es el de validar que la implementación de nuestra lógica de negocio es correcta.

En estos tests falsearemos la implementación a usar de todo componente de infraestructura. Es decir, allá donde definamos un puerto en nuestros casos de uso, inyectaremos un doble de test para que no hagan operaciones de entrada/salida pero poder validar la interacción del dominio con estos componentes. 

## Test de integración
Estos serían un tipo de test unitario donde el objeto de test es alguna implementación de uno de nuestros puertos.

Es decir, en el caso del test unitario, habríamos falseado mediante un doble de test la interface de dominio UserRepository, mientras que en el test de integración lo que haremos será justamente testear la implementación de MySqlUserRepository para validar que se comporta como esperamos.

## Capas de Arq. Hexagonal en cada tipo
* Aceptación: Todo
* Unitario: Aplicación y dominio (la infra se mockea)
* Integración: Infraestructura