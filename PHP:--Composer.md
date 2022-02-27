 Composer es una herramienta que ayuda a gestionar las dependencias (similar a maven o npm) 

 Composer permite la “autocarga”, quiere decir que me evito agregar la directiva require y otras para importar archivos

Composer require de un archivo de configuracion para saber que archivos “autocargar”, este archivo es composer.json

el archivo composer.json es un objeto de javascript donde defino la estructura de mis archivos

Comando
```
composer dump
```

Uso:
```php
<?php

require __DIR__ . '/vendor/autoload.php';
```
## Packagist
https://packagist.org/

* Repositorio principal de composer
* Fuente de paquetes PHP
* Podemos buscar todo tipo de librerias

Agregar librerias
```
composer require <nombre>
```

## Equivalencias en PHP/JS
| PHP           | JS            |
|---------------|---------------|
| vendor        | node_modules  |
| composer.json | package.json  |
| composer.lock | package-lock.json |
| composer      | npm           |
| comando composer require | comando npm install |
