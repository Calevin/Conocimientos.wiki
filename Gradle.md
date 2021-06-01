# Características

* Sirve para automatización de código abierto
* Es código abierto
* Se centra en: Flexibilidad y Rendimiento
* Se puede usar Groovy o Kotlin
* Gestión de dependencias 

# Gradle wrapper
* Define la versión de gradle del proyecto
* Descarga la versión de gradle si el usuario no tiene dicha versión
* Se configura en el fichero gradle-wrapper.properties

# Plugins
* Conjunto de tareas preconstruidas
* Plugins del core: https://docs.gradle.org/current/userguide/plugin_reference.html
* Tienen una o más tareas que pueden ser llamadas por el usuario 

https://docs.gradle.org/current/userguide/plugin_reference.html

# Tareas
* Es la unidad de trabajo de Gradle
* Al ejecutar una tarea podemos indicar el nivel de información que se muestre por pantalla
* Mostrar todas las tareas -> gradle tasks (--all)
* Ejecución: gradle (-d/-i/-w/-q) tarea 

| Nivel | información Significado |
|-------|-------------------------|
| -d    | Muestra los log con etiqueta debug o superior |
| -i    | Muestra los log con etiqueta info o superior |
| -w    | Muestra los log con etiqueta warning o superior |
| -q    | Muestra los log con etiqueta error |

# Repositorios
* Definir repositorios -> tarea repositories
* Repositorios existentes -> jcenter, mavenLocal, mavenCentral, google…
* Se pueden definir repositorios propios

# Dependencias
* Implementation
* CompileOnly
* RuntimeOnly 

# Multiproyecto
Configurar el fichero settings.gradle
```groovy
Include ':proyecto'
Project(':proyecto').projectDir = new File("ruta-proyecto")
```

Configurar fichero build.gradle
```groovy
Implementation project(':proyecto') 
```
