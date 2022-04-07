
## Modo attach + interactive

Si el proceso principal del container esta fallando y el container no arranca se puede ver el error en el log

| Name, shorthand   | Description | 
|-------------------|------------------------------------------|
|--attach , -a      | Attach STDOUT/STDERR and forward signals |
|--interactive , -i | Attach container's STDIN |

```
docker start -ai <nombre container|ID container>
```