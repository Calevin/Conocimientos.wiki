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