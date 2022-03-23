```
ccze -A < /var/log/syslog | less -R
```

```
cat /var/log/syslog | ccze -A | less -R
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