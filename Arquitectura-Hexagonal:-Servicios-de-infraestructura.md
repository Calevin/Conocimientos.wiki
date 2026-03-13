NOTA: Los repositorios también son servicios de infraestructura.
Ejemplos, servicios de notificación del sistema, puede tener una interface e implementaciones para slack, mail, etc
```php
// Estamos en el dominio (no tenemos dependencias externas)
namespace Video\Module\Notification\Domain;

interface Notifier {
  public function notify(NotificationText $text, NotificationType $action)
}
```

```php
// Dependencias traídas desde el dominio
use Video\Module\Notification\Domain\NotificationText
use Video\Module\Notification\Domain\NotificationType
use Video\Module\Notification\Domain\Notifier

// Estamos en la infraestructura de este modulo
namespace Video\Module\Notification\Infraestructure\Notifier;

final class SlackNotifier implements Notifier {
  public function __contruct(string $hookUrl, array $settings) {//...} //ESPECIFICO PARA SLACK
  public function notify(NotificationText $text, NotificationType $action) {//...} //LÓGICA ESPECIFICA
}
```

## Aspectos a tener en cuenta:

1. Las particularidades de cada adaptador/implementación de nuestras interfaces las especificaremos a través de inyección vía constructor. Ejemplos:
* Conexión con base de datos en repositorios
* Sender y credenciales SMTP en servicio de notificación vía email
* Canal y API Key en servicio de notificación vía Slack
* ...
2. Evitaremos el acoplamiento estructural en nuestras interfaces no acoplando los contratos, lógica, o flujo de llamadas a conceptos relacionados con alguna de nuestras implementaciones.
3. Permite usar implementaciones fake de servicios como el de envío de email para ejecutar los tests.