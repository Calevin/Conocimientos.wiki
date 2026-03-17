* Son DTOS
* Inmutables
* Expresa una petición
* No tiene side effects (nos viene muy bien para poder cachearlas)
* Devuelve algo, NO una entidad de negocio, si no un DTO, que va al QueryBus

En CQRS, una Query representa la intención de pedir unos datos a nuestro sistema sin que ello acabe alterando el estado del mismo.
No es más que un DTO (objeto de transferencia de datos) el cuál representa la petición que queremos consultar. Por ejemplo, si quisiéramos ver el detalle de un vídeo:
```php
final class FindVideoQuery implements Query
{
    private $id;
    public function __construct(string $id)
    {
        $this->id = $id;
    }
    public function id(): string
    {
        return $this->id;
    }
}
```

Esta Query nos llegaría a nuestro QueryHandler, el cuál crearía el Value Object de VideoId (de esta forma estaríamos validando que la Query cumpla con los requisitos de nuestro dominio).

Luego el QueryHandler enviaría estos datos al caso de uso (VideoFinder), el cuál ya se encargaría de ir al Repositorio para recuperar el vídeo, devolverlo y transformarlo en un VideoResponse.

```php
namespace CodelyTv\Mooc\Videos\Domain;

final class VideoFinder
{
    private $repository;

    public function __construct(VideoRepository $repository)
    {
        $this->repository = $repository;
    }

    public function __invoke(VideoId $id): Video
    {
        $video = $this->repository->search($id);

        $this->ensureVideoExists($id, $video);

        return $video;
    }

    private function ensureVideoExists(VideoId $id, Video $video = null): void
    {
        if (null === $video) {
            throw new VideoNotFound($id);
        }
    }
}
```

El trabajar con Queries nos ayuda a separar mejor nuestro dominio, también nos permite cachear muy fácilmente (al no tener side-effects).

NOTA: ver **proyecciones** las cuales nos ayudarán a que nuestras Queries sean más simples, veloces y eficaces.

## Ejemplo:

* [VideoGetController](https://github.com/CodelyTV/cqrs-ddd-php-example/blob/12bda8290dda1b42294ea63d1c631ead1bdb376f/applications/mooc_backend/src/Controller/Video/VideoGetController.php): Controlador que recibe la petición por HTTP para obtener un determinado vídeo
* [FindVideoQuery](https://github.com/CodelyTV/cqrs-ddd-php-example/blob/12bda8290dda1b42294ea63d1c631ead1bdb376f/src/Mooc/Videos/Application/Find/FindVideoQuery.php): DTO que representa la query que lanzaremos al QueryBus. Esta query contiene el identificador del vídeo que queremos encontrar. En el caso de la búsqueda de cursos no hará falta especificar este el identificador.
* [FindVideoQueryHandler](https://github.com/CodelyTV/cqrs-ddd-php-example/blob/12bda8290dda1b42294ea63d1c631ead1bdb376f/src/Mooc/Videos/Application/Find/FindVideoQueryHandler.php): Clase que recibirá el DTO anterior por parte del QueryBus y deberá ejecutar el caso de uso. Siempre seguirá estos pasos:
1. Convierte propiedades del DTO en ValueObjects del dominio
2. Ejecuta el caso de uso
3. Convierte la respuesta del caso de uso en un DTO a devolver al QueryBus ([VideoResponseConverter](https://github.com/CodelyTV/cqrs-ddd-php-example/blob/f0a53f6d7a1e8475cf161fa109c584aaef347aa1/src/Context/Video/Module/Video/Domain/VideoResponseConverter.php))
* [VideoFinder](https://github.com/CodelyTV/cqrs-ddd-php-example/blob/12bda8290dda1b42294ea63d1c631ead1bdb376f/src/Mooc/Videos/Domain/VideoFinder.php): Caso de uso / Application Service
* [VideoResponse](https://github.com/CodelyTV/cqrs-ddd-php-example/blob/12bda8290dda1b42294ea63d1c631ead1bdb376f/src/Mooc/Videos/Application/Find/VideoResponse.php): DTO a devolver al QueryBus con la respuesta obtenida
* [video_get.feature](https://github.com/CodelyTV/cqrs-ddd-php-example/blob/12bda8290dda1b42294ea63d1c631ead1bdb376f/tests/applications/mooc_backend/features/video/video_get.feature): Test de aceptación del endpoint para obtener un vídeo a través de HTTP 
* [FindVideoTest](https://github.com/CodelyTV/cqrs-ddd-php-example/blob/12bda8290dda1b42294ea63d1c631ead1bdb376f/tests/src/Mooc/Videos/Application/Find/FindVideoTest.php): Test unitario del caso de uso
