# Administración de Servidores Linux

* Ubuntu Server 18.04: uso mayormente como servidor web (sha256sum)
* CentOS Server 7: uso mayormente empresarial
_versiones LTS (actualizaciones de software por al menos 5 años)_

## Permisos
```
--cambia permisos
sudo chmod u+x archivo.txt
--cambiar permisos
sudo chown nuevo-usuario:grupo-usuarios nombre-del-archivo 
```
### Permisos
* '-' = 0
* x = 1
* w = 2
* r = 4
### Grupos
* El usuario propietario: u.
* El grupo: g.
* El resto de usuarios: o.
* Para todos: a.
### Formato octal
| Octal | Decimal | Permisos | Representacion |
|:-----:|:---:|--------------|----------------|
| 0     | 000 | Sin permisos | --- |
| 1     | 001 | Ejecución    | --x |
| 2     | 020 | Escritura    | -w- |
| 3     | 021 | Escritura+Ejecución | -wx |
| 4     | 400 | Lectura      | r-- |
| 5     | 401 | Lectura+Ejecución | r-x |
| 6     | 420 | Lectura+Escritura | rw- |
| 7     | 421 | Lectura+Escritura+Ejecución | rwx |

## Terminal
chvt: Cambia de terminal
tty: Muestra la terminal actual
who: Muestra los usuarios conectados a nuestro sistema
w: Hace lo mismo que el comando who pero muestra más información
ps: Muestra los procesos corriendo. Con los modificadores -ft y tty podemos filtrar para ver las conexiones de los usuarios
kill: Mata un proceso. Con el modificador -9 fuerzo el cierre del mismo

## Monitoreo de procesos
| Comando  | Info |
| -------- | ----- |  
| ps       | Listar procesos |
| jobs     | listar procesos |
| fg       | Volver proceso a primer plano |
| nohup [comando] | Ejecuta comando y guarda el output en nohup.out |
| top      | proceso top |
| free -h  | info de la memoria |
| du       | Info del uso de disco |
| du -hsc [directorio] | Info del uso de disco del directorio|
| htop     | top interactivo |
```
sudo ps auxf | sort -nr -k 3 | head -5: Muestra los 5 procesos que más uso hacen del CPU
sudo ps auxf | sort -nr -k 4 | head -5: Muestra los 5 procesos que más uso hacen de la memoria RAM
```
_enviar proceso a segundo plano: ctrl+z_

## Red
| Comando  | Info |
| -------- | ----- |  
| ifconfig | para ver nuestra ip |
| ip a     | para ver nuestra ip |
| hostname | Para ver el nombre/identificador de nuestro equipo en todas las redes podemos |
| route -n | Ver qué dispositivo nos permite acceso a Internet |
| nslookup nombredominio.ext |  identificar las IPs de diferentes dominios  |
| netstat -ltn  | verificaremos puertos esté en escucha |
| netstat -ltnp | verificaremos puertos esté en escucha, ver programa |
| netstat -ltnpu | verificaremos puertos esté en escucha, ver programa |
| dig <url> @l27.0.0.1 | info del dominio |

## Manejo de paquetes
### Red Hat / CentOS / Fedora
.rpm Red Hat Package Manager.

Base de datos RPM, localizada en var/lib/rpm
| comando            | Info |
|--------------------|-------------------------------------------------------------|
| rpm -qa            | Listar todos los rpms instalados en la máquina. (query all) |
| rpm -i paquete.rpm | Realizar la instalación de un paquete. (install) |
| rpm -e paquete.rpm | Remover un paquete del sistema. (erase) |
Repositorios yum Permite instalar un paquete desde un repositorio sin tener que conocer la ruta del archivo o las dependencias.
yum install paquete

### Debian / Ubuntu
.deb Debian package management.

Base de datos DPKG, localizada en /var/lib/dpkg
| comando             | Info |
|---------------------|-------------------------------------------------------------|
| dpkg -l             | Listar todos los debs instalados en la máquina.|
| dpkg -i paquete.deb | Realizar la instalación de un paquete.|
| dpkg -r paquete.deb | Remover un paquete del sistema.|
| dpkg-reconfigure paquete | Volver a ejecutar el asistente de configuración si está disponible.|
| apt update  | Actualiza la información local sobre los repositorios de Ubuntu |
| apt upgrade | Actualiza los programas |
| apt install paquete  | Instalar paquete |
| snap install paquete | Instala un paquete con el nuevo gestor de paquetes de Canonical, snap |

## Usuarios
| comando             | Info |
|---------------------|-------------------------------------------------------------|
| id     | Muestra el identificador único de mi usuario, del grupo al que pertenezco y los grupos de los cuales formo parte |
| whoami | Muestra que usuario soy |
| passwd | Cambia la contraseña del usuario actual |
| cat /etc/passwd | Muestra todos los usuarios del sistema operativo |
| cat /etc/shadow | Muestra las contraseñas del sistema operativo |
| sudo useradd [usuario] | Crea un usuario |
| sudo adduser [usuario] | Crea un usuario y solicita un password, además de otros datos |
| sudo userdel [usuario] | Borra un usuario |
| history              | Muestra todos los comandos usados anteriormente |
| sudo usermod         | Modifica un usuario |
| cat /usr/sbin/nombre_de_comando | Muestra el contenido de un comando |
| su - [usuario]   | Switch User, cambia de usuario |
| groups [usuario] | Muestra a que grupos pertenece cierto usuario |
| sudo gpasswd -a [usuario] [grupo] | Agrega un usuario a un grupo |
| sudo gpasswd -d [usuario] [grupo] | Quita a un usuario de un grupo |
| usermod -aG [grupo] [usuario]     | Agrega un usuario a un grupo |
| sudo -l | Muestra que permisos tiene el usuario actual |
| pwscore | Evalúa si una contraseña es buena o mala del 0 al 100 |
| ulimit  | Muestra los permisos que tiene el usuario actual |
| ulimit -u numero | Cambia la cantidad de procesos que mi usuario puede ejecutar |
| sudo vi /etc/security/time.conf | Modifica el archivo que indica en que horarios pueden conectarse ciertos usuarios |

_nota: para usar pwscore en Ubuntu instalar libpwquality-tools_

### PAM
 PAM es un mecanismo para administrar a los usuarios de nuestro sistema operativo. Nos permite autenticar usuarios, controlar la cantidad de procesos que ejecutan cada uno, verificar la fortaleza de sus contraseñas, ver la hora a la que se conectan por SSH, entre otras.

## SSH
 SSH es un protocolo que nos ayuda a conectarnos a nuestros servidores desde nuestras máquinas para administrarlos de forma remota.
| comando             | Info |
|----------------------|-------------------------------------------------------------|
| /etc/ssh/sshd_config | archivo de configuracion |
| ssh-keygen           | para generar las llaves |
| ssh-copy-id -i directorio_de_llave/id_rsa.pub nombre_usuario@direccion_ip_del_servidor | copiar la llave pública al servidor |
| ssh usuarop@direccion_ip_del_servidor | conectarnos de forma remota (usa llave por defecto) |
| ssh -vvvv usuarop@direccion_ip_del_servidor | conectarnos de forma remota (usa llave por defecto) modo verboso |
| ssh -i ~/.ssh/<llave_nombre> usuarop@direccion_ip_del_servidor | indicando la llave especificamente |

```
--Restringit el acceso a ROOT
--1) Modificar /etc/ssh/sshd_config
PermitRootLogin no
AllowUsers <nombre_usuario>
AllowGroups <nombre_grupo>
--2) Reiniciar servicio
sudo service sshd restart
```

## Servicios
| comando             | Info                              |
|---------------------|-----------------------------------|
| sudo systemctl status  [servicio]  |  Estado de un servicio |
| sudo systemctl enable  [servicio]  |  Habilita un servicio |
| sudo systemctl disable  [servicio] |  Deshabilita un servicio |
| sudo systemctl start  [servicio]   |  Enciende un servicio |
| sudo systemctl stop  [servicio]    |  Apaga un servicio |
| sudo systemctl restart  [servicio] |  Reinicia un servicio |
| sudo systemctl list-units -t service --all |  Lista los servicios del sistema |
| sudo journalctl -fu  [servicio] |  Muestra el log de un servicio |
| sudo journalctl --disk-usage |  Muestra cuanto pesan los logs en el sistema operativo |
| sudo journalctl --list-boots |  Muestra los booteos de la computadora |
| sudo journalctl -p "critic|notice|info|warning|error" |  Muestra mensajes de determinada categoría de nuestros logs |
| sudo journalctl -o json |  Muestra los logs en formato json |

## Servidores Web
| comando             | Info                              |
|---------------------|-----------------------------------|
| curl -I localhost  |  ver servidor que esta sirviendo |

### NGINX Amplify 
 Es una herramienta SaaS que permite realizar el monitoreo de NGINX y NGINX Plus. Los factores que permite monitorear son el rendimiento, configuraciones con análisis estático. parámetros del sistema operativo, así como PHP-FPM, bases de datos y otros componentes.

## MySQL
| comando             | Info                              |
|---------------------|-----------------------------------|
| sudo vim /etc/mysql/debian.cnf | para recuperar password |
| sudo mysql_secure_installation | |

## LOGs
| comando             | Info                              |
|---------------------|-----------------------------------|
| find RUTA type TIPO | -type f para files, ejemplo find /etc f|
```
--En la ruta de logs busque todos los logs y que sean archivos
find /var/log/ -name "*.log" -type f
--Archivos modificados en el último tiempo (10 minutos)
sudo find /etc/ -mtime 10
-- el 2 es para filtrar salidas de error, ver:
-- 0 -> Archivos de Entrada
-- 1 -> Archivos de Salida
-- 2 -> Archivos de Error
sudo find /etc/ -mtime 10 2> /dev/null
--AWK ejemplos
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c

awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -nr


awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -nr
```

## Seguridad
### Malas prácticas

* No desactivar el usuario root
* Realizar un login con usuario y password (sin ssh)
* No validar la versión de software usada
* Utilizar comandos r* o telnet
* No identificar los servicios y puertos abiertos en el S.O
* No gestionar correctamente los permisos de los usuarios
### Revisar actualizaciones
#### CentOS
```
yum check-update --security
yum update security
```
#### Ubuntu
```
apt-get update
apt-get upgrade
```
### Superficie de Ataque 
La Superficie de Ataque es el conjunto de vulnerabilidades o datos conocidos que pueden ser explotados por un atacante informático. Cada servicio de nuestras aplicaciones es un nuevo punto de entrada a nuestra red. No solo debemos proteger nuestros servidores, también debemos proteger todos los servicios que corren en él.

### Lynis
Lynis es una herramienta que analiza nuestros servidores y para darnos algunas recomendaciones. La estudiaremos más a fondo en una próxima clase.
| comando             | Info                              |
|---------------------|-----------------------------------|
| sudo lynis audit system | Realiza un escaneo del sistema operativo, mostrándonos sugerencias y el estado de peligro de ciertos detalles en nuestra distribución |

[Tutorial de Lynis: aprende a auditar la seguridad de tu Linux](https://www.welivesecurity.com/la-es/2014/09/01/tutorial-de-lynis-aprende-auditar-seguridad-linux/)

[Can Lynis create a HTML report?](https://cisofy.com/faq/can-lynis-create-a-html-report/)
### OWASP
También existen frameworks o manuales como OWASP que nos explican las características de aplicaciones web vulnerables y cómo programarlas de forma segura.

### Firewall ufw
Los Firewalls son herramientas que monitorean el tráfico de nuestras redes para identificar amenazas e impedir que afecten nuestro sistema.

En Ubuntu Server podemos usar ufw (Uncomplicated Firewall) para crear algunas reglas, verificar los puertos que tenemos abiertos y realizar una protección básica de nuestro sistema

| comando             | Info                              |
|---------------------|-----------------------------------|
| sudo ufw status       | Muestra el estado (activo/inactivo) y las reglas del firewall. Con el modificador numbered me muestra las reglas numeradas |
| sudo ufw allow puerto | Habilita un puerto |
| sudo ufw enable | Enciende el firewall |
| sudo ufw delete [numero_de_regla] | Borra una regla |
| sudo ufw allow from [direccion_ip] proto protocolo to any port puerto | Restringe las direcciones ip que pueden conectarse a cierto puerto. Recordar que SSH trabaja con el protocolo TCP |
| sudo ufw reset | Elimina todas las reglas |

_Recomendación: Abrir al público únicamente el puerto 80 (http), 443 (https). Para un conjunto de IP’s específicas, habilitar el puerto 22 (ssh)_

### Escaneo (con Kali)
| comando             | Info                              |
|---------------------|-----------------------------------|
| nmap -sV -sC -0 -oA [nombre_archivo_salida] [dirección_ip_del_servidor] | Realiza un mapeo de la red |
| nikto -h ip_del_host -o [nombre_archivo_salida] | Escanea vulnerabilidades en un servidor |

### Link
[How to Setup Nginx as a Reverse Proxy for Apache on Ubuntu 18.04 VPS](https://www.atlantic.net/vps-hosting/how-to-setup-nginx-as-a-reverse-proxy-for-apache-on-ubuntu-18-04-vps/)
```
server{
	listen 127.0.0.1:80;
	server_name 127.0.0.1;
	location /nginx_status {
		stub_status on;
		allow 127.0.0.1;
		deny all;
	}
}
```