## Ventajas
* Sintaxis elegante
* Eloquent ORM
* Soporte a largo plazo (LTS)
* Comunidad activa 
* Seguridad integrada

## Crear proyecto
```composer create-project laravel/laravel <nombre_ejemplo>```

## Carpetas
* app: Contiene la lógica principal de la aplicación, como
controladores y modelos
* bootstrap: Archivos de inicialización y configuración
* config: Configuración de la aplicación, como bases de datos y
servicios
* database: Migraciones y seeders para gestionar la base de datos
* public: Recursos estáticos accesibles públicamente, como
imágenes y archivos CSS/JS
* resources: Plantillas de vistas, archivos de idioma y recursos
no compilados
* routes: Definiciones de rutas para manejar las solicitudes
entrantes

## Primer migración
```php artisan migrate```