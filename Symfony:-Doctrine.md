## Agregar dependencias
```
composer require doctrine/orm
composer require doctrine/doctrine-bundle
```
## Crear base de datos
en env.local
```
###> doctrine/doctrine-bundle ###
DATABASE_URL="mysql://root:P4ssw0rd@127.0.0.1:3306/db_calevin?serverVersion=5.7&charset=utf8mb4"
###< doctrine/doctrine-bundle ###
```
 Comando
```
php bin/console doctrine:database:create
```

## Crear entidad
```
php bin/console make:entity
```

## Crear archivo de migracion
Agregar dependencias
```
composer require doctrine/doctrine-migrations-bundle
```
Crear archivo
```
php bin/console make:migration
```
Correr archivo de migracion
```
php bin/console doctrine:migrations:migrate
```



