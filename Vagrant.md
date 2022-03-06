## Agregar box
```
vagrant box add aspyatkin/ubuntu-20.04-server
```

Vagrantfile correspondiente
```
Vagrant.configure("2") do |config|
  config.vm.box = "aspyatkin/ubuntu-20.04-server"
end
```
```
config.vm.provider «virtualbox» do |vb|

    vb.name = ubuntu-server-1

    vb.memory = 2048

    vb.cpus = 2

en
```