## dns_probe_finished_nxdomain (web outlook)
 Modificar archivo
```
$ vim /etc/resolv.conf.head
-----------------------------------------
# OpenDNS servers
nameserver 208.67.222.222
nameserver 208.67.220.220
```
 Ejecutar
```
$  resolvconf -u;cat /etc/resolv.conf 
```
Fuente: https://bbs.archlinux.org/viewtopic.php?id=171085