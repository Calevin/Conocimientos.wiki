## Dependencia
```
composer require orm-fixtures --dev
```

## Creacion
```
php bin/console make:fixture
```
## Ejemplo (para entidad Tarea)
```php
<?php

namespace App\DataFixtures;

use App\Entity\Tarea;
use Doctrine\Bundle\FixturesBundle\Fixture;
use Doctrine\Persistence\ObjectManager;

class TareaFixtures extends Fixture
{
    public function load(ObjectManager $manager): void
    {
        for ($i=0; $i < 20; $i++) { 
            $tarea = new Tarea();

            $tarea->setDescripcion(" Tarea de prueba - $i");

            $manager->persist($tarea);
        }

        $manager->flush();
    }
}
```

## Comando creacion de datos de prueba
```
php bin/console doctrine:fixtures:load
```