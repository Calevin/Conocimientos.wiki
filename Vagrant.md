## ¿Qué es Vagrant?
Es un software para automatizar las operaciones que se realizan con los hipervisores:
* Crear, configurar, parar, suspender y destruir máquinas virtuales
* Gestionar redes
* Compartir espacios de disco entre guest y host
* Manejar distintos tipos de hipervisores
* También permite automatizar la provisión de software de la máquina virtual

Todo ello en un fichero de texto que puede formar parte del código fuente del proyecto, por lo que puede subirse al control de versiones y ser compartido por todos los desarrolladores

## Comandos
Crea un Vagrantfile
```
vagrant init ubuntu/xenial64
```
Startear la maquina (Si la box no existe, se intenta descargar)
```
vagrant up
```
Apagar la maquina
```
vagrant halt
```
Suspender la maquina
```
vagrant suspend
```

##  config.vm
```ruby
 config.vm.box = "ubuntu/xenial64"
 config.vm.box_check_update = true
 config.vm.box_url = "http://la.box.com "
 config.vm.hostname = "mazinger"
 config.vm.provider = "virtualbox"
 config.vm.provision "shell", path: "provision.sh"
 config.vm.synced_folders ".", "/vagrant"
```

## Agregar box
```
vagrant box add aspyatkin/ubuntu-20.04-server
```

Vagrantfile correspondiente
```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "aspyatkin/ubuntu-20.04-server"
end
```
```ruby
config.vm.provider "virtualbox" do |vb|
    #vb.gui = true
    vb.name = ubuntu-server-1
    vb.memory = 2048
    vb.cpus = 2
en
```

## Comunicándonos con la máquina virtual: 
### SSH
* Para entrar en la máquina (provisionarla a mano, configurar los servicios, etc)
* Se requiere un cliente ssh
```
vagrant ssh
vagrant ssh -c 'ls -la' (pasando comandos)
vagrant ssh -p (se deja la autenticación al usuario)
```
La clave privada que se usa está en: ```.vagrant/machines/default/virtualbox/private_key```

### Directorios compartidos (synced folders)
Sincroniza un directorio de la máquina host en la máquina guest; trabaja con las herramientas de tu máquina y, a la vez, compilar y/o ejecuta los recursos en la máquina guest.

Por defecto vagrant comparte el directorio del proyecto (donde está el Vagrantfile) en el directorio /vagrant

El sistema por defecto solo sincroniza cuando se hace vagrant up o vagrant reload. NO SIRVE para desarrollar.

* Hay que usar rsync (unidirecional)
```
config.vm.synced_folder ".", "/vagrant", type: "rsync"
```
Y lanzar en el host el comando
```
vagrant rsync-auto
```
La sincronización se lleva a cabo desde host a guest

* O NFS o SMB (bidireccional):
```
config.vm.synced_folder ".", "/vagrant", type: "nfs"
```
Se requiere un servidor NFS (o SMB) en el host => se requiere red privada

