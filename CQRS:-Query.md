* Son DTOS
* Inmutables
* Expresa una petición
* No tiene side effects (nos viene muy bien para poder cachearlas)
* Devuelve algo

En CQRS, una Query representa la intención de pedir unos datos a nuestro sistema sin que ello acabe alterando el estado de tal. 
n sí no es más que un DTO (objeto de transferencia de datos) el cuál representa la petición que queremos consultar. Por ejemplo, si quisiéramos ver el detalle de un vídeo:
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

namespace Mooc\Videos\Application\Find;

use Shared\Domain\Bus\Query\Query;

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



