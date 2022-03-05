---
### Scope y funciones anonimas 
Para usar variables del scope superior en los closures, es necesario usar el **"use"** y entre paréntesis las variables.
```php
        $jobs = Job::all();
        $limitMonths = 15;

        $filterClosure = function (array $job) use ($limitMonths) {
            return $job['months'] > $limitMonths;
        };

        $jobs = array_filter($jobs->toArray(), $filterClosure);
```
---

### Traits 
Los Traits son pequeños conjuntos de funcionalidad que podemos inyectar en nuestras clases.

En momentos específicos queremos compartir cierta parte de código con una clase pero no queremos necesariamente que forme parte de la cadena de herencia.

Un trait se declara creando un nuevo archivo, muy parecido a una clase pero en vez de class se utiliza la palabra trait. Para que una clase utilice un trait, se deberá usar dentro de la clase la palabra use y el nombre del trait.

```php
<?php

namespace App\traits;

trait  HasDefaultMonthsDuration{
//...
}
```
Uso:
```php
<?php
namespace App\Models;

use App\Traits\HasDefaultImage;

class Job extends Model {
    use HasDefaultImage;
```