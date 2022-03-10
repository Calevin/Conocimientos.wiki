### SSH
* Para usa para entrar en la máquina (provisionarla a mano, configurar los servicios, etc)
* Se requiere un cliente ssh
```
vagrant ssh
//(pasando comandos): 
vagrant ssh -c 'ls -la' 
//(se deja la autenticación al usuario): 
vagrant ssh -p 
```
La clave privada que se usa está en: ```.vagrant/machines/default/virtualbox/private_key```

## Directorios compartidos (synced folders)
Sincroniza un directorio de la máquina host en la máquina guest; trabaja con las herramientas de tu máquina y, a la vez, compilar y/o ejecuta los recursos en la máquina guest.

### Por defecto
Por defecto vagrant comparte el directorio del proyecto (donde está el Vagrantfile) en el directorio /vagrant

El sistema por defecto solo sincroniza cuando se hace vagrant up o vagrant reload. NO SIRVE para desarrollar.

### rsync 
 Hay que usar rsync (unidirecional)
```
config.vm.synced_folder ".", "/vagrant", type: "rsync"
```
Y lanzar en el host el comando
```
vagrant rsync-auto
```
La sincronización se lleva a cabo desde host a guest

### NFS o SMB
* O NFS o SMB (bidireccional):
```
config.vm.synced_folder ".", "/vagrant", type: "nfs"
```
Se requiere un servidor NFS (o SMB) en el host => se requiere red privada
```
config.vm.network "private_network", ip: "192.168.33.10"
```
y haber instalado el plugin
```
vagrant plugin install vagrant-winnfsd
```

