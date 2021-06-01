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

