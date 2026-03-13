## El Evento de Dominio
En el contexto de Domain-Driven Design (DDD), un Evento de Dominio es una notificación de que algo relevante ha sucedido en el negocio. No se trata de un cambio técnico (como un clic en un botón), sino de un hecho con significado para los expertos del dominio que ya ha ocurrido y es inmutable.

Características principales:
* **Nombre en pasado**: Se nombran usando verbos que indican finalización, por ejemplo: PedidoCapturado, FacturaGenerada o EnvíoDespachado.
* **Inmutabilidad**: Como representan algo que ya pasó, no pueden ser alterados.
* **Contenido**: Transportan los datos necesarios (payload) para que otros interesados puedan reaccionar a ese cambio de estado sin necesidad de consultar la base de datos inmediatamente.

## Relación con la Arquitectura Hexagonal
La Arquitectura Hexagonal busca aislar la lógica de negocio de las tecnologías externas. Los Eventos de Dominio actúan como el mecanismo de comunicación predilecto para mantener ese aislamiento, especialmente cuando se busca bajo acoplamiento.

1. Comunicación hacia el exterior
En la Arquitectura Hexagonal, el núcleo no debe conocer detalles de la infraestructura (bases de datos, colas de mensajería, servicios de terceros).

Cuando ocurre un cambio importante en el Dominio, este publica un evento.

Un Adaptador de Salida captura ese evento y lo traduce a una tecnología específica, como enviar un mensaje a RabbitMQ o un correo a través de SendGrid.

2. Desacoplamiento de Casos de Uso
Si un proceso de negocio debe disparar acciones secundarias (ej: al comprar un producto, actualizar stock y enviar email), el Caso de Uso principal no debería llamar directamente a todos esos servicios.

El Caso de Uso simplemente emite el evento VentaRealizada.

Otros componentes (subscritores) reaccionan a ese evento de forma independiente. Esto evita que el código de la lógica central se "ensucie" con dependencias que no le corresponden.

3. El patrón "Outbox" y la consistencia
Una crítica común en implementaciones mediocres es disparar eventos directamente desde la entidad de dominio, lo que puede causar errores si la transacción de la base de datos falla pero el evento ya se envió. En una arquitectura hexagonal robusta, se suele usar un Puerto de Salida para asegurar que el evento se persista o se envíe solo si la operación principal fue exitosa.

## Ejemplo
```php
// EN EL DOMINIO
namespace CodelyTv\Context\Video\Module\Video\Domain;

// Interface
use CodelyTv\Shared\Domain\Bus\Event\DomainEventPublisher;

final class Video
{
    private $id;
    private $title;
    private $url;
    private $courseId;

    // ℹ️ Constructor por defecto. Útil por ejemplo para recuperar instancias de videos en un determinado estado a través de la base de datos.
    public function __construct(VideoId $id, VideoTitle $title, VideoUrl $url, CourseId $courseId)
    {
        $this->id       = $id;
        $this->title    = $title;
        $this->url      = $url;
        $this->courseId = $courseId;
    }

    // Named Constructor o Constructor Semántico
    public static function create(
        DomainEventPublisher $publisher, // ℹ️ Inyectamos el publicador
        VideoId $id,
        VideoTitle $title,
        VideoUrl $url,
        CourseId $courseId
    ): Video
    {
        $video = new self($id, $title, $url, $courseId);

        $publisher->publish(
            new VideoCreatedDomainEvent(
                $id->value(),
                [
                    'title'    => $title->value(),
                    'url'      => $url->value(),
                    'courseId' => $courseId->value(),
                ]
            )
        );

        return $video;
    }
}
```

```php
final class VideoCreator // ℹ️ Servicio de Aplicación / Caso de uso de crear nuevo vídeo!
{
    private $repository;
    private $publisher;

    public function __construct(VideoRepository $repository, DomainEventPublisher $publisher)
    {
        $this->repository = $repository;
        $this->publisher  = $publisher;
    }

    public function create(VideoId $id, VideoTitle $title, VideoUrl $url, CourseId $courseId)
    {
        $video = Video::create($id, $title, $url, $courseId); // ℹ️ Creamos el vídeo (¡Sólo registrando el evento, no publicándolo!)

        $this->repository->save($video); // ℹ️ Guardamos el vídeo en nuestro sistema de persistencia

        $this->publisher->publish(...$video->pullDomainEvents()); // ℹ️ Obtenemos los distintos eventos que se han podido registrar en la entidad, y los publicamos
    }
}
```

Nota ver: [Named Constructor o “Constructor Semántico”](https://codely.com/blog/screencasts/constructores-semanticos/)