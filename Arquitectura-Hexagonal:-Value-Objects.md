
Los Value Objects (VO) son clases que se identifican por el valor que representan.

Por ejemplo, cuando hablamos de nuestras entidades de dominio como puede ser Video, éstas tienen un atributo que será el identificador. Por lo tanto, si cambia el título del vídeo, seguimos entendiendo que se trata del mismo vídeo ya que tiene el mismo identificador.

En cambio, los conceptos de dominio que modelemos usando el patrón VO, serán elementos como por ejemplo la URL de los vídeos. Con lo cuál, si cambia su valor, ya no representará el mismo concepto. Por esto decimos que se identifican por el valor que contienen.

Ejemplo ```VideoUrl```:

```php
final class VideoUrl extends StringValueObject
{
    public function __construct(string $value)
    {
        $this->guardValidUrl($value); // ℹ️ Validación en el momento de instanciación. No permitimos tener un VideoUrl con un null por ejemplo.

        parent::__construct($value);
    }

    private function guardValidUrl(string $url)
    {
        if (false === filter_var($url, FILTER_VALIDATE_URL)) {
            throw new \InvalidArgumentException(sprintf('The url <%s> is not well formatted', $url));
        }
    }
}
```

### Aporte
1. **Semántica de dominio**: Tener nuestros propios tipos con conceptos de dominio como VideoUrl, UserRange, Rating, etc. nos ayudará a que el código sea más legible y a que nuestro código exprese mejor los conceptos de nuestro dominio.

2. **Cohesión**: Desde el momento en el que tenemos una clase para modelar las URLs de los vídeos, la lógica relacionada estará autocontenida en esta clase. De tal forma que la lógica está mucho más cerca de los datos que necesita. Esto redunda en los 2 beneficios que comentamos en el vídeo:

* **Evitar comprobaciones redundantes**: Desde el momento en el que me llega algo de tipo VideoUrl, me puedo ahorrar todas las comprobaciones que podría llegar a tener duplicadas a lo largo de mi código al respecto. Es decir, en el momento de instanciación del VideoUrl es cuando validaremos que sea una URL válida, con lo cuál, podremos dar esto por hecho en el momento de recibir una instancia de la clase y evitar tener que comprobar si es null.
* **Imán de lógica**: La primera vez que introducimos un determinado VO en nuestro sistema puede que no le veamos mucho sentido quizá, pero a medida que exploramos la aplicación seguro nos iremos encontrando con pequeñas porciones de lógica que, por falta de no tener un lugar ideal donde ubicarlas, las hemos implementado en servicios o modelos que han engordado demasiado.

