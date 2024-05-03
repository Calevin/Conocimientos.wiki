## ¿Qué es?
Eloquent es el ORM (Object-Relational Mapping) incorporado en el framework de desarrollo web Laravel

## Ventajas
* Simplifica el acceso y la manipulación a la BD
* Sintaxis Elegante y Expresiva
* Validación Integrada
* Relaciones Eloquent
* Migraciones y Seeder

## Migraciones
* Las migraciones en Laravel son archivos que permiten definir y gestionar la estructura de la base de datos de manera programática, utilizando código en lugar de realizar cambios directos en la base de datos
* Estos archivos describen los cambios en las tablas, índices y restricciones de la base de datos de manera controlada y versionada
* Las migraciones facilitan la colaboración en equipo, la reversión de cambios y el despliegue de la base de datos en diferentes entornos

### Comando crear migracion
```php artisan make:migration create_books_table```

### Comando ejecutar migracion
```php artisan migrate```

## Seeders
* Los seeders en Laravel son archivos que se utilizan para poblar la base de datos con datos de prueba o predeterminados
* Permiten crear registros de forma automática en las tablas de la base de datos, lo que es útil para llenar la base de datos con datos iniciales necesarios para el desarrollo y las pruebas de la aplicación
* Los seeders se utilizan en conjunto con las migraciones para asegurarse de que la base de datos esté en un estado coherente antes de iniciar las pruebas o el desarrollo de la aplicación

## Comando crear Seeders
```php artisan make:seed BooksTableSeeder```

## Comando ejecutar Seeders
```php artisan db:seed --class=BooksTableSeeder```


