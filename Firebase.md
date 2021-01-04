# Firebase
 Firebase es un Backend como Servicio (BaaS)

## Servicios de Firebase para la Web:

* Cloud Firestore: Almacenamiento y sincronización de los datos de nuestra aplicación a escala global, funciona como una base de datos NoSQL.
* Autenticación: Autenticación de usuarios de manera simple, rápida y segura con email y contraseña, redes sociales o mensajes de texto.
* Cloud Storage: Almacenar y atender nuestros archivos (imágenes, vídeos, etc) a la escala de Google.
* Cloud Messaging: Envío de mensajes y notificaciones segmentadas.
* Hosting: El sistema de Google Cloud para almacenar la información de nuestra página web.
* Cloud Functions: Administración del código de backend necesario para desplegar nuestras aplicaciones a los servidores de Google Cloud.
* Integraciones: Podemos conectar las funciones de Firebase a otros servicios de Google (Google Ads, Google Marketing Platform, entre otras) o incluso a servicios de terceros como Slack, Data Studio y BigQuery.

## Firestore
* Firestore es una base de datos NoSQL en formato JSON (guarda la información como documentos)
* El formato JSON con super poderes, tenemos toda la flexibilidad para utilizar o no los atributos que necesitemos, podemos utilizar otros tipos de estructuras de datos pero al final siempre resulta en JSON
* Tiene soporte de Google Cloud, es decir, es increíblemente escalable y se multiplica por diferentes regiones para mejorar el performance de nuestras aplicaciones
* Cross Platform: Soporta y construye herramientas de desarrollo para todas las plataformas (mobile, web y backend)
* Soporte offline
* Operaciones por lotes, es decir, multiples updates, deletes y todo este tipo de operaciones al mismo tiempo 
* Manejo de transacciones 
* Manejo diferentes tipos de datos: string, number, array, object, boolean, nested objects, null
* Se pueden crear subcolecciones.
* Las consultas con el SDK son flexibles, expresivas y eficientes.

## Consultas en real time
Las Consultas en real time son la capacidad de obtener la información de nuestra base de datos y actualizarla en nuestra aplicación cada vez que la modificamos desde cualquier sitio. A diferencia de otros servicios, Firebase notifica a nuestras aplicaciones cada vez que cambia la información la información que estamos consumiendo, así mejoramos la performance de nuestra aplicación porque no debemos consultar todo el tiempo a la base de datos.

## Hosting
 Caracteristicas: 
* Aplicaciones web
* Contenido estático y dinámico
* CDN, caché sobre SSDs
* Seguro (HTTPS)
* Tamaño
* Tipo de contenido
* Rápido y fácil despliegue
* Fácil rollbacks

### Despliegue
```
# Instalación:
npm install -g firebase-tools

# Login
firebase login

# Iniciar el proyecto
firebase init
# seleccionamos la opción "Hosting", buscamos el id de nuestro proyecto y seleccionamos las opciones de nuestros archivos estáticos

# Desplegar nuestra aplcación
firebase deploy
```

### Redirects, rewrites y headers
Cuando desplegamos nuestras aplicaciones con Firebase Hosting necesitamos un archivo firebase.json donde podemos configurar la siguiente información:

* public: (obligatorio) indica la carpeta o directorio con nuestros archivos estáticos.
* ignore: Muchos archivos y carpetas (el directorio node_modules, por ejemplo) los necesitamos para trabajar en entornos de desarrollo, no para desplegar nuestra aplicación, podemos omitirlos y ahorrarnos algo de tiempo al subir las diferentes versiones del proyecto.
* redirects: Podemos configurar algunas rutas de nuestra aplicación para que apunten a algún sitio web o a otra parte de nuestra aplicación.
* rewrites: Así como los redirects, podemos configurar algunas rutas o patrones de nuestra aplicación, pero en vez de cambiar la URL, vamos a seleccionar el archivo estático que debe aparecer en estas rutas especiales.

```json
{
  "hosting": {
    "public": "public", 
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ],
    "redirects": [
      {
        "source": "/posts",
        "destination": "/",
        "type": 301
      }
    ],
    "rewrites": [ 
      {
        "source": "/**",
        "destination": "/index.html"
      }
    ],
    "headers": [ 
      {
        "source": "**/*.@(jpg|jpeg|gif|png)", 
        "headers":[
          {
            "key": "Cache-Control",
            "value": "max-age=7200"
          }
        ]
      }
    ]
  }
}
```