* Son DTOS
* Inmutables
* Expresa una intención/acción (algo que ya ocurrió por otro lado es un evento)
* Tiene side effects
* No devuelve nada

En CQRS, un Command representa la intención de realizar una operación en nuestro sistema que acabe modificando el estado de tal.
En sí no es más que un DTO (objeto de transferencia de datos) el cuál representa la acción que queremos hacer. Por ejemplo, si quisiéramos cambiar el nombre de un usuario podríamos tener un Command tal que:
```php
final class RenameUserCommand extends Command
{
    private $userId;
    private $newName;
    public function __construct(string $userId, string $newName)
    {
        $this->userId  = $userId;
        $this->newName = $newName;
    }
    public function userId(): string
    {
        return $this->userId;
    }
    public function newName(): string
    {
        return $this->newName;
    }
}
```

El ```Command``` es lanzado desde un **Caso de uso** y **vía Command Bus** le llegaría a un ```CommandHandler```, el cuál crearía dos Value Objects: UserId y UserName (de esta forma estaríamos validando que los valores del Command cumplen con los requisitos de nuestro dominio).

Luego el CommandHandler enviaría estos datos a su correspondiente caso de uso, el cuál ya se encargaría de ir al Repositorio para recuperar el usuario, cambiarle el nombre, volverlo a persistir y luego lanzar el evento de nombre modificado.

Utilizar Commands nos ayuda a reutilizar el código de una manera muy sencilla. También hemos visto que se adapta muy bien cuando tenemos aplicaciones que exigen un alto rendimiento y cuando tenemos equipos grandes.