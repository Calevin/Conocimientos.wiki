### En el server instalar no-ip
...
### Abrir puerto del server
En el server abrir el puerto correspondiente
1) Habilitar ufw
```sudo ufw enable```
2) Abrir puerto
```sudo ufw allow 8080/tcp```

### En el router crear una regla de Port Forwarding
* ir a Advanced
* ir a Forwarding
en Port Forwarding Table crear o editar la existente:
```
Local IP = 192.168.0.XX
Local Start Port = 8080
Local End Port = 8080
External IP = 0.0.0.0
External Start Port = 8080
External End Port = 8080
Protocol = TCP
Descipttion = Al serveer
Enabled = On
```



