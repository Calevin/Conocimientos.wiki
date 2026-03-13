## Características
0. También llamados casos de uso, son acciones que puede realizar el usuario.
1. Son los puntos de entrada a nuestra aplicación. Es decir, los controladores de línea de comandos o de nuestra API HTTP invocarán a los servicios de aplicación.
2. Representan de forma atómica un caso de uso de nuestro sistema. En caso de modificaciones del estado de nuestra aplicación:
* Podrán hacer las de barrera transaccional con el sistema de persistencia.
* Publicarán los eventos de dominio respectivos.
3. Coordinan las llamadas a los distintos elementos de nuestro sistema para ejecutar un determinado caso de uso.
4. Les llamaremos indistintamente Servicio de Aplicación como caso de uso.
5. Son servicios cuya implementación dependerá de factores externos.

```php
//Capa dominio
namespace MOOC\Module\Video\Domain;

final class VideoFinder {
  private $repository;

  public function __contructor(VideoRepositoty $repository) {...}
```