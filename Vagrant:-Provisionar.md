## Provisionar
Automatizar la instalación y configuración de servicios en una infraestructura de IT

## Opciones para provision con vagrant:
### Provision con shell (Script bash)
Desde script bash que se ejecutan en la máquina virtual a través de SSH
* Es la manera más sencilla
* Adecuada solo para provisionamientos sencillos
* Si lo que deseamos es simplemente subir ficheros de la máquina host a la guest:
```ruby
 config.vm.provision "file", source: "/path/to/source" , destination: "."
```

Ejemplo:
```ruby
config.vm.provision "shell", inline: <<-SHELL
 apt-get update
 apt-get install -y nginx
 sed -i -e 's/\\/var\\/www\\/html/\\/vagrant/g /etc/nginx/sites-enabled/default
 systemctl restart nginx
SHELL
```

### Herramientas dedicadas
Usando herramientas dedicadas a la automatización de infraestructuras:
* Ansible
* Puppet
* Chef

### Configuracion
```
vm.config.provision
```
Pueden añadirse varias provisiones combinando los tipos que queramos (bash, ansible, puppet, …)

## La provision se ejecuta cuando:
* Al hacer ```vagrant up``` (la primera vez que se crea la máquina virtual)
* Cada vez que se pase **--provision**: ```vagrant up --provision```
* Siempre si el provisionador ha sido marcado como run always
* Al hacer ```vagrant reload```
* Al hacer ```vagrant provision```

## Provisión con ansible
### Ventajas:
* Sintaxis declarativa; más clara que shell script
* Los módulos oficiales son idempotentes:
* idempotentes: Aplicar varias veces la misma acción produce el mismo resultado que aplicarla una sola vez
* idempotentes: Si algo ya se hizo, no se vuelve a hacer

### Inconvenientes:
* Hay que instalar ansible
* Hay que aprender ansible
