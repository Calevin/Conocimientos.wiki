## Usos:
con less (-A colores raw ANSI y -R para interpretarlas)
```
ccze -A < /var/log/syslog | less -R
```
El -C lo que hace es convertir la marca de tiempo de Unix en algo fácil de leer.
```
ccze -AC < /var/log/syslog | less -R
```
con cat
```
cat /var/log/syslog | ccze -A | less -R
```
con tail
```
tail -f -n 100 /var/log/syslog | ccze
```

### Fuction
```bash
tailc () {
    tail $@ | ccze -A
}
```
USO
```
tailc -F -n 50 /var/log/syslog
```

## Links
https://github.com/cornet/ccze

https://github.com/cornet/ccze

https://www.ochobitshacenunbyte.com/2018/10/09/ccze-colorea-los-registros-del-sistema-en-linux/

