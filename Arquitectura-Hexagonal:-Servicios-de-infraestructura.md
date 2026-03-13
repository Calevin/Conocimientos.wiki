NOTA: Los repositorios también son servicios de infraestructura.

Un servicio de infraestructura es una acción **del sistema**, ejemplo servicio de notificación del sistema, puede tener una interface e implementaciones para slack, mail, etc

```php
// Estamos en el dominio (no tenemos dependencias externas)
namespace MOOC\Module\Notification\Domain;

interface Notifier {
  public function notify(NotificationText $text, NotificationType $action)
}
```

```php
// Dependencias traídas desde el dominio
use MOOC\Module\Notification\Domain\NotificationText
use MOOC\Module\Notification\Domain\NotificationType
use MOOC\Module\Notification\Domain\Notifier

// Estamos en la infraestructura de este modulo
namespace MOOC\Module\Notification\Infraestructure\Notifier;

final class SlackNotifier implements Notifier {
  public function __contruct(string $hookUrl, array $settings) {//...} //ESPECIFICO PARA SLACK
  public function notify(NotificationText $text, NotificationType $action) {//...} //LÓGICA ESPECIFICA
}
```

## Otro ejemplo:
```
Controller (Infraestructura)
app/api/controller/video/VideoGetController.scala

Application Service (Application)
mooc/video/application/search/VideosSearcher.scala

Model (Dominio)
mooc/video/domain/Video.scala

Repository contract - Interface -  (Dominio)
mooc/video/domain/VideoRepository.scala

Repository implementation (Infraestructura)
mooc/video/infrastructure/repository/DoobieMySqlVideoRepository.scala
```
## Aspectos a tener en cuenta:

1. Las particularidades de cada adaptador/implementación de nuestras interfaces las especificaremos a través de inyección vía constructor. Ejemplos:
* Conexión con base de datos en repositorios
* Sender y credenciales SMTP en servicio de notificación vía email
* Canal y API Key en servicio de notificación vía Slack
* ...
2. Evitaremos el acoplamiento estructural en nuestras interfaces no acoplando los contratos, lógica, o flujo de llamadas a conceptos relacionados con alguna de nuestras implementaciones.
3. Permite usar implementaciones fake de servicios como el de envío de email para ejecutar los tests.

## Importante evitar el acoplamiento estructural
El acoplamiento estructural es Cuando nos hemos desacoplado a nivel de código de una implementación gracias a una interface, pero esta interface sigue exponiendo semántica de la implementación, nos obliga a usar los métodos en un determinado orden, o en resumen la interface y su uso se ve influenciado por alguna implementación