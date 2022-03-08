## Provisionar
Automatizar la instalación y configuración de servicios en una infraestructura de IT

## Opciones para provision con vagrant:
### Script bash
Desde script bash que se ejecutan en la máquina virtual a través de SSH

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