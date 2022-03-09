```
proyecto/
  ├─ assets/ Ficheros front como css, js, imágenes, etc...
  ├─ bin/ Ejecutables para comandos de consola
  ├─ config/ Archivos de configuración (paquetes instalados, rutas, servicios)
  ├─ public/ Document root de nuestra app, posteriormente se encontrarán los ficheros assets
  ├─ src/ Se encuentran todos los ficheros que forman la aplicación
    ├─ Command/ Comandos ejecutables a través de la consola
    ├─ Controller/ Controladores
    ├─ DataFixtures/ Datos de prueba
    ├─ Entity/ Entidades de base de datos
    ├─ EventSubscriber/Capturadores de eventos
    ├─ Form/ Formularios
    ├─ Migrations/ Ficheros de migración usados para mantener un versionado de la base de datos
    ├─ Repository/ Gestionan las entidades, son los encargados de realizar consultas a la base de datos
    ├─ Security/ Contiene clases para el soporte de seguridad
    ├─ Twig/ Contiene extensiones de twig
  ├─ templates/ Vistas en twig
  ├─ tests/ Test de pruebas
  ├─ translations/ Traducciones (ficheros de diccionario)
  ├─ var/ Contiene ficheros de cache y logs
  └─ vendor/ Librerías de terceros (bundles)
  └─.env Este fichero contiene opciones que cambian de una máquina a otra (por ejemplo, de la máquina de 
```