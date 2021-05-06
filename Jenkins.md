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