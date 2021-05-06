* Jenkins es open source, escrito en Java y corre en JVM. 
* Es una herramienta extensible al tener un ecosistema de plugins, también se puede escribir plugins propios con Java.
* Permite escalar de manera horizontal y verticalmente (puede correr trabajos concurrentemente en una sola máquina o escalar horizontalmente con "slaves" y controlar varios nodos).
* Se puede escribir "jobs" o unidades de trabajo en código (Pipelines as code)

## En docker
VER: https://www.jenkins.io/doc/book/installing/docker/
```
docker run -p 8080:8080 -p 50000:50000 jenkins/jenkins:lts
```
Despues desde un navegador ingresar a http://127.0.0.1:8080/

## Usuarios
* Para crear ir a ```Manage Jenkins/ Manage Users/ Create user``` en caso de crear).
* Para editar o borrar solo se debe dar clic en user id deseado, después elegir opción Configurar o Borrar
VER: 
https://github.com/jenkinsci/google-login-plugin
https://www.jenkins.io/solutions/github/

## Jobs
* Los Jobs que se ejecutan son controlados por el Build Executor.
* Hay diferentes tipos de Jobs: Freestyle project, Pipeline, folder, Multi-configuration project, etc.
* Cada vez que ocurre una ejecución de un Job se añade un numero al Build History y sirve para tener auditorias de cuál trabajo fue el último success o fail.
* Por cada job, Jenkins crea un folder dentro de su workspace (/var/lib/jenkins/workspace/).
* Un build es una ejecución de un Job. Cada job tiene su Build History.

### Parametrizaciones de un Jobs:
#### Categoria: Build Triggers
* Trigger builds remotely (e.g., from scripts): Tienes para correrlo por una API
* Build after other projects are built: Si termino de ejecutar job A quiero correr job B, unicamente si job A fue estable.
* Build periodically: Acepta la sintaxis de un CRON jobs (Corre cada minuto cada X dia)
* GitHub hook trigger for GITScm polling: Cuando tengamos un push en Github el job se va ejecutar

#### Categoria: Build Environment
* Delete workspace before build starts: (Importante que lo marquen) si tu corres tu job y modificas tu job y dejas files (algo) en la proxima ejecucion va estar. Queremos que el subfolder este limpio.
* Use secret text(s) or file(s): Para añadir secretos -> Bindings: Llaves o variables de entorno o algo que no deberia estar expuesto a otros usuarios te permite guardarlo y accesarlo atraves de script.
* Abort the build if it’s stuck: Si el job fallo o el S.O. fallo -> Timeout minutes: 3 --> Si paso 3 minutos que cancele el build y falle (Poner como una variable global por comando)
* Add timestamps to the Console Output: Marcar para ver el tiempo de ejecucion en consola

## Plugins

Los plugins son unidades que extiende a Jenkins, después de instalarlo nuestra herramienta puede hacer algo nuevo.
Recomendable opción "Download now and Install after restart": Jenkins se va a encargar de ejecutar todos los Jobs que estaban corriendo -> va a instalar el plugin -> va a reinicia la máquina -> No va a aceptar otros trabajos hasta que esté de nuevo disponible.

Menu: Manage Jenkins -> Global Tool Conf -> <nueva seccion del plugin>

VER: https://plugins.jenkins.io/

## Encadenar jobs
Para conectar jobs podemos hacerlo de dos formas, basicamente:
* Un job escuchando a otro, y en función de su estado success, fail etc. se ejecute -> (ejemplo de watchers)
* La otra manera es desde un job (padre), llamar a explícitamente a otro job (hijo) para esto es necesario agregar un build step de tipo **Trigger/call build on other projects** esta opción tiene la potencialidad de que se puede pasar parametros del job padre al hijo

## Pipeline
Los Pipelines nos permiten configurar nuestros Jobs con código en lugar de hacerlo en la interfaz visual. En Jenkins los hay de dos maneras: Scripting y Declarative.
```
pipeline {
  agent any
  tools {
    nodejs 'node-11.0.0'
  }

  options {
    timeout(time: 2, unit: 'MINUTES')
  }

  stages {
    stage('Install dependencies') {
      steps {
        sh 'cd jenkins-tests && npm i'
      }
    }
    stage('Run tests') {
      steps {
        sh 'cd jenkins-tests && npm t'
      }
    }
  }
}
```
VER: https://www.jenkins.io/doc/book/pipeline/

## Slaves
Los Slaves nos permiten correr Jobs distribuidamente. Se conecta al Jenkins master y este le delega trabajos al Slave como si fuese otra máquina puede ser virtual, física como quieras hacerlo, nos permite escalar horizontalmente.




## Links:
https://github.com/elbuo8/platzi-scripts