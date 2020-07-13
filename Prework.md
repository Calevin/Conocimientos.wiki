# Buenas Prácticas y Entorno de Desarrollo

## Crear llave SSH
Es una forma para autenticarnos (una firma) mediante criptografía asimétrica; se crean dos tipos de llaves:

Llave pública: puede compartirse. Crea un texto plano, ese contenido nos generará un texto cifrado.
Llave privada: no se comparte. Crea un texto plano que descifra el texto generado por la llave pública.
```
--Crea la llave:
ssh-keygen -t rsa -b 4096 -C "this is a key"
```
rsa: las iniciales de los creadores del algoritmo.
-b 4096: número de bits a usar.
-C "": comentario.
Se crearán dos llaves:

#### id_rsa: llave privada.
* cat id_rsa.pub: nos mostrará el contenido, nos va a permitir desencriptar los mensajes.
#### id_rsa.pub: llave pública.
* cat id_rsa.pub: nos mostrará el contenido, se usa para conectarnos a servidores.

## Instalación de Ubuntu Bash en Windows
### Configuraciones para windows 10

* Configuraciones -> For developers -> Activar la opción “Developers mode”
* Control Panel -> Programs -> Turn Wnidows features on or off -> Habilitar “Windows subsystem for Linux” -> Reiniciar PC

### Instalar terminar de Ubuntu

* Ir a la Microsoft Store
* buscar “ubuntu” -> Instalar -> Abrir
* Escribir una contraseña y un usuario

### Instalar nodejs

* curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
* Confirmar con tu contraseña
* sudo apt-get install -y nodejs
* Confirmar con: node -v

### Configurar VSC
* Seccion de “Extensiones” -> Buscar: Remote - WSL -> Instalar

## ¿Que es EsLint?
ESLint es una herramienta de análisis de código estático para identificar patrones problemáticos encontrados en el código JavaScript.

### Instalación de EsLint
```
sudo npm install -g eslint
```
o
```
sudo npm i -g eslint
```

### Configuración de Eslint
```
npx eslint --init
❯ To check syntax and find problems
❯ JavaScript modules (import/export)
❯ React
? Does your project use TypeScript? (y/N) N
? Where does your code run? Browser
❯ Use a popular style guide
? Which style guide do you want to follow? Airbnb: https://github.com/airbnb/javascript
? What format do you want your config file to be in? JavaScript
? Would you like to install them now with npm? (Y/n) Y
```
## NodeJS
 Node es el entorno de ejecución para JavaScript en el lado del servidor, está basado en el motor V8 de Google Chrome. Fue creado por Ryan Dahl en el 2009, es Open Source y multiplataforma. 

## Cómo escribir un buen README
No hay un estándar sobre cómo escribir un buen README, cada proyecto es diferente y depende de cada uno. Pero hay ciertas partes que sí o sí debería contener un buen README.

* Nombre: Especificamos cómo se llama nuestro proyecto.
* Descripción: es donde diremos para qué exactamente es el proyecto, qué problemas resuelve y cualquier información relevante.
* Instalación: muestra los pasos específicos para instalar el proyecto. Por lo general se muestra un pedazo del código necesario para la instalación.
* Cómo usar: describe rápidamente casos de uso en los cuales se puede usar el proyecto, además de mostrar funcionalidades.
* Cómo contribuir: si es un proyecto open source se describe acá la forma en la que deberían crearse las contribuciones.
* Licencia: muestra la licencia que tiene el proyecto.

# Link
[Curso](https://platzi.com/clases/prework/)