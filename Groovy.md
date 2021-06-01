# Metodos

* No es necesario indicar el tipo de retorno
* No es necesario indicar el tipo de los parámetros
* Siempre devuelven un valor
* Si el método tiene parámetros, no es obligatorio poner los paréntesis

```groovy
def suma (x,y){
 x + y
}

def resultado = suma 3, 4
```

# Gradle wrapper
* Define la versión de gradle del proyecto
* Descarga la versión de gradle si el usuario no tiene dicha versión
* Se configura en el fichero gradle-wrapper.properties

# Plugins
* Conjunto de tareas preconstruidas
* Plugins del core: https://docs.gradle.org/current/userguide/plugin_reference.html
* Tienen una o más tareas que pueden ser llamadas por el usuario 

# Tareas (I)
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