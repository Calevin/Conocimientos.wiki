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

