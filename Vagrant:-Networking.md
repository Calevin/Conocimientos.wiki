## Tres maneras de networking
### Forwarded ports
```
config.vm.network "forwarded_port", guest: 80, host: 8080, host_ip: "127.0.0.1"
```
* Los puertos de la máquina host son redirigidos a los puertos de la máquina guest.
* Útil cuando no son muchos los servicios que usamos en guest.
* Se puede acceder desde otras máquinas que estén en la misma red que el host.
* Se puede restringir el acceso mediante los modificadores **guest_ip** y **host_ip**

### Redes públicas
```
config.vm.network "public_network"
```
* La máquina virtual, de cara a la red, es otro equipo más.
* Todos los equipos de la red pueden acceder a ella

 Se puede obtener IP:
* Por DHCP (opción por defecto)
```config.vm.network "public_network"```
* Estática
```config.vm.network "public_network", ip:"192.168.0.17"```

### Redes privadas
```
config.vm.network "private_network", ip: "192.168.33.10"
```
* Útil cuando queremos montar clusters de máquinas virtuales que se comuniquen entre ellas

Sólo se puede acceder desde la máquina host, Se asigna una IP privada a la máquina guest:
* Mediante DHCP: ```config.vm.network "private_network", type: "dhcp"```
* Estática: ```config.vm.network "private_network", ip: "192.168.50.4"```
