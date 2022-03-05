---
### Scope y funciones anonimas 
Para usar variables del scope superior en los closures, es necesario usar el **"use"** y entre paréntesis las variables.
```php
        $limitMonths = 15;

        $filterClosure = function (array $job) use ($limitMonths) {
            return $job['months'] > $limitMonths;
        };
```
---