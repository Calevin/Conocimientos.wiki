# Maven
## Que es?
 Herramienta para compilar y manejar dependencias...

## Artefacto
 Conjunto que incluye: código fuente, estructura de carpetas, identificador, grupo y numero de versión.

## Arquetipo
 Plantilla de proyecto, incluye artefactos por defecto

```XML
 <groupId>com.calevin.maven</groupId>
 <artifactId>unartefacto</artifactId>
 <version>0.1</version>
 <packaging>maven-archetype</packaging>
```

## Bill of Materials (BOM)
 Mas flexible que un parent pom, permite definir una serie de dependencias para ser incluidas todas juntas

```XML
<dependencyManagement>
   <dependencies>
      <dependency>
         <groupId>com.calevin.maven</groupId>
         <artifactId>mibomjpa</artifactId>
         <version>0.1</version>
         <type>pom</type>
         <scope>import</scope>
      </dependency>
   </dependencies>
</dependencyManagement>
```
## Nexus
 Repositorio remoto de artefactos...

 Comando para subir artefacto:
```
mvn:deploy
```
### Settings 
 Es requerido configurar el servidor de nexus en el archivo settings de mvn

```XML
 <servers> 
    <server>
        <id>proyectoscalevin</id>
        <username>calevin</username>
        <password>pass</password>
    <server> 
 </servers>
```
 Después  en el pom del proyecto a subir hay que settear:

```XML
<distributionManagement>
  <repository>
    <id>miproyecto</id>
	<url>http://minexus.com/repository/miproyecto</id>
  </repository>
</distributionManagement>
```

## POM.XML
 Define como los artefactos van a construirse y su ciclo de vida

```XML
<groupId>
<artifactId>
<version>
```
### POM.XML (padre)

 Padre:
```XML
 <groupId>com.calevin.maven</groupId>
 <artifactId>proyectopadre</artifactId>
 <version>0.1</version>
 <packaging>pom</packaging>
```

 En el proyecto hijo va:
```XML
<parent>
   <groupId>com.calevin.maven</groupId>
   <artifactId>proyectopadre</artifactId>
   <version>0.1</version>
   <packaging>jar</packaging>
</parent>
```
Para que la version de una dependencia en el pom padre va a pisar la version de la misma dependencia en los hijos
 Padre:
```XML
<dependencyManagement>
   <dependencies>
      <dependency>
         <groupId>
         <artifactId>
         <version>
      </dependency>
   </dependencies>
</dependencyManagement>
```
## Multi Modulo
 Un conjunto de artefactos como si fuera un artefacto indivisible
Pom Padre:
```XML
<modules>
  <module>dominio</module>
  <module>app</module>
  <module>infra</module>
</modules>

```
## Ciclo de vida
* Validar: ```validate``` validate the project is correct and all necessary information is available
* Compilar: ```compile``` compile the source code of the project
* Test: ```test``` test the compiled source code using a suitable unit testing framework. These tests should not require the code be packaged or deployed
* Package: ```package``` take the compiled code and package it in its distributable format, such as a JAR.
* Verifiy: ```verify``` run any checks on results of integration tests to ensure quality criteria are met
* Install:  ```install ``` install the package into the local repository, for use as a dependency in other projects locally
* Deploy: ```deploy``` done in the build environment, copies the final package to the remote repository for sharing with other developers and projects.

## Dependencias

 Instalación manual de dependencias:
```mvn install:install-file -Dfile=non-maven-proj.jar -DgroupId=some.group -DartifactId=non-maven-proj -Dversion=1 -Dpackaging=jar```

```XML
<dependencies>
  <dependency>
    <groupId><groupId>
    <artifactId><artifactId>
    <version><version>
    <scope></scope>
  </dependency>
</dependencies>
```
### Scopes
 Se define en que fase se requiere la dependencia 

#### ```compile``` 
* Default scope (used if none is specified)
* Compile dependencies are available in all classpaths of a project.
* Those dependencies are propagated to dependent projects.

#### ```provided```
* Indicates you expect the JDK or a container to provide the dependency at runtime.
* This scope is only available on the compilation and test classpath, and is not transitive.

#### ```runtime```
* This scope indicates that the dependency is not required for compilation, but is for execution.
It is in the runtime and test classpaths, but not the compile classpath.

#### ```test```
* Only available for the test compilation and execution phases.
* This scope is not transitive.

#### ```system```
* This scope is similar to provided except that you have to provide the JAR which contains it explicitly. 

## Versionado
## Plugin
 Un plugin permite realizar una serie de tareas que están ligadas al ciclo de vida de Maven
### Personalizar plugin 
 Se puede personalizar los plugins:
```XML
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.6.1</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
        </plugins>
    </build>
```
**NOTA:** no es necesario definir el jdk asi, es solo un ejemplo de parametrizar un plugin

### Plugin: Compiler

* **compiler:compile** Compilar src
* **compiler:testcompile** Compilar test

### Plugin: Test
* **surefire:test**
### Plugin: War (parte del ciclo de vida package)
* **war:war**
### Plugin: Install
* **install:install**
### Plugin: Clean

## Goal
 Tareas a ejecutar

## Propiedades 

```XML
<properties>
  <mi.propiedad>valor</mi.propiedad>
</properties>
...
 <groupId>${mi.propiedad}</groupId>
```
### Propiedades implicitas
 Propiedades propias de maven, ejemplo:
```XML
    <properties>
        <maven.compiler.target>1.8</maven.compiler.target>
        <maven.compiler.source>1.8</maven.compiler.source>
    </properties
``` 
