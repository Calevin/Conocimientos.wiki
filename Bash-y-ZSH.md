# Bash
## Funcion ejemplo
```bash
imprimir_argumento () {
  # -r para que sea readonly
  local -r primer_arg=$1 
  echo "Argumento:"
  echo $primer_arg
}
```
 NOTA: con `$@` se obtienen todos los argumentos

 Comprobar el tipo
```bash
$ type imprimir_argumento
hola is a shell function
```
 Ver contenido
```bash
$ declare -f hola
hola () {
	local -r primer_arg=$1 
	echo "Primer arg:"
	echo $primer_arg
}
```

## Ver origen de comandos
 listar alias
```
alias
```
 Ver comandos/binarios/etc
```
command -v git
```
 Ver todas las versiones instaladas
```
which -a git
```
 Buscar archivo por nombre
```
# instalar
sudo apt install mlocate
# actualizar cache
sudo updatedb
# usar
locate nombreArchivo.txt 
```

## Ejemplo
 Listar containers docker

```bash
if docker ps >/dev/null 2>&1; then
  container=$(docker ps | awk '{if (NR!=1) print $1 ": " $(NF)}' | fzf --height 40%)

  if [[ -n $container ]]; then
    container_id=$(echo $container | awk -F ': ' '{print $1}')

    docker exec -it $container_id /bin/bash || docker exec -it $container_id /bin/sh
  else
    echo "You haven't selected any container! ༼つ◕_◕༽つ"
  fi
else
  echo "Docker daemon is not running! (ಠ_ಠ)"
fi
```

## Link
https://devhints.io/bash

Tipos de condicionales: http://tldp.org/LDP/Bash-Beginners-Guide/html/sect_07_01.html

[VS Code shell-format](https://marketplace.visualstudio.com/items?itemName=foxundermoon.shell-format)

[A shell parser, formatter, and interpreter. ](https://github.com/mvdan/sh)

[shellcheck (web)](https://www.shellcheck.net/)

[Bats (testing)](https://github.com/bats-core/bats-core)

https://explainshell.com/