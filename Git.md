### Comandos

| Comando                          | Info                                                                                     | Categoria  |
|----------------------------------|------------------------------------------------------------------------------------------|:----------:|
| git config --list                | list all the settings Git | CONFIG |
| git config --list --show-origin  | gives the source file of the config setting. | CONFIG |
| git diff <hash1> <hash2> archivo | Compara entre commits | DIFF |
| git rm --cached archivo          | Elimina los archivos del área de Staging | BORRADO |
| git rm --force                   | Elimina los archivos de Git y del disco duro. | BORRADO |
| git reset --soft <hash commit>   | Borramos todo el historial y los registros de Git pero se guardan los cambios del Staging| BORRADO |
| git reset --hard <hash commit>   | Borramos toda la información de los commits y del área de staging se borra del historial.| BORRADO |
| git reset HEAD                   | sacar archivos del área de Staging. | BORRADO |


### Stashing
| Comando                          | Info                                                                                     | Categoria  |
|----------------------------------|------------------------------------------------------------------------------------------|:----------:|
| git stash                        | Agregar los cambios al stash | STASH |
| git stash save "mensaje identificador" | Agregar los cambios al stash con mensaje identificador | STASH |
| git stash pop                       | Recuperar y sacar de la lista el último estado del stashed | STASH |
| git stash pop stash@{<num_stash>}   | Para recuperar los cambios de un stash específico y eliminarlo del stash | STASH |
| git stash apply stash@{<num_stash>} | Para aplicar los cambios de un stash específico (sin eliminarlo del stash) | STASH |
| git stash list                      | Ver la lista de cambios guardados en Stash  | STASH |
| git stash branch <nombre_de_la_rama> | Para crear una rama y aplicar el stash mas reciente | STASH |
| git stash branch <nombre_de_la_rama> stash@{<num_stash>} | Para crear una rama y aplicar un stash específico | STASH |
| git stash drop                      | Para eliminar los cambios más recientes dentro del stash (el elemento 0) | STASH |
| git stash drop stash@{<num_stash>}  | Para eliminar los cambios de un stash especifico | STASH |
| git stash clear                     | Eliminar todos los elementos del stash | STASH |
| git stash -u                        | Para agregar un archivo que estén en el staging (git stash --include-untracked) | STASH | 
| git stash show                      | muestra los cambios registrados en el stash | STASH | 
| git stash show -p stash@{1} | muestra los cambios registrados en un stash especifico | STASH |

### Log
| Comando                          | Info                                                                                     | Categoria  |
|----------------------------------|----------------------------------------------------------------------------------------------------------|:----------:|
| git log -3                                  | Limitamos el número de commits.                                                               | LOG |
| git log -p                                  | Explica el número de líneas que se cambiaron y te muestra que se cambió en el contenido.      | LOG |
| git shortlog                                | Indica cuantos commits ha realizado un usuario, mostrando el usuario y el titulo de sus commits.  | LOG |
| git shortlog -sn                            | Indica que commits ha realizado un usuario, mostrando el usuario y el titulo de sus commits.  | LOG |
| git shortlog -sn --all --no-merges          | Indica que commits ha realizado un usuario, incluyendo commits borrado, excluyendo merge commits  | LOG |
| git log --stat                              | Explica el número de líneas que se cambiaron brevemente.                                      | LOG |
| git log --author=“Name Author”              | Commits realizados por autor que cumplan exactamente con el nombre.                           | LOG |
| git log -S “Por contenido”                  | Buscar los commits con el contenido dentro del archivo.                                       | BUSCAR |
| git log --grep=“INVIE” –i                   | Busca los commits que cumplan sin importar mayúsculas o minúsculas.                           | BUSCAR |
| git log --grep=“INVIE”                      | Busca a los commits que cumplan tal cual está escrito entre las comillas.                     | BUSCAR |
| git log index.html                          | Busca los commits en un archivo en específico.                                                | BUSCAR |
| git log --after=“2018-1-2”                  | Fecha                                                                                         | FECHA |
| git log --after=“today”                     | Fecha                                                                                         | FECHA |
| git log --after=“2018-1-2” --before=“today” | Commits para localizar por fechas.                                                            | FECHA |
| git log --oneline                           | Te muestra el id commit y el título del commit.                                               | PRETTY |
| git log --decorate                          | Te muestra donde se encuentra el head point en el log.                                        | PRETTY |
| git log --graph --oneline --decorate        | Formateado                                                                                    | PRETTY |
| git log --pretty=format:"%cn hizo un commit %h el dia %cd" | Muestra mensajes personalizados de los commits.                                | PRETTY |

### Branching

| Comando                         | Info                                                                                     | Categoria  |
|---------------------------------|------------------------------------------------------------------------------------------|:----------:|
| git branch                      | listar branchs                   | BRANCHING |
| git branch -r                   | listar branchs remotos           | BRANCHING |
| git branch -a                   | listar branchs locales y remotos | BRANCHING |
| git show-branch --all           | list all branchs + info          | BRANCHING |


### Limpieza
| Comando                          | Info                                                                                     | Categoria  |
|---------------------------------|------------------------------------------------------------------------------------------|:----------:|
| git clean --dry-run             | Ver que se va a borrar | BORRADO |
| git clean -f                    | Borrar                 | BORRADO |
| git clean -f-d                  | Borrar también directorios    | BORRADO |
| git clean -f -X                 | Borrar ignorando el gitignore | BORRADO |

### Re-Escribir la historia
| Comando                          | Info                                                                    | Categoria  |
|---------------------------------|--------------------------------------------------------------------------|:----------:|
| git reflog              | Ver TODA la historia |  |
| git checkout <hash>     | Moverte a un commit  | |
| git reset --hard <hash> | Perderá todo lo que se encuentra en staging y en el Working directory y se moverá el head al commit  | |
| git reset --soft <hash> | Recuperará todos los cambios diferentes al commit <hash>, se agregan al staging, se mueve el head al commit <hash> | |
| git merge <hash> | Merge con commit especifico | |
| git checkout -b <nombre_branch> <hash> | Recuperar branch | |


### Blame
| Comando                          | Info                                                                    | Categoria  |
|---------------------------------|--------------------------------------------------------------------------|:----------:|
| git blame <ARCHIVO>             | muestra quien hizo cada cosa linea por linea |  |
| git blame ARCHIVO -L<l1>,<l2>| muestra quien hizo cada cosa linea por linea en lineas indicadas |  |


### Conflictos
Recuerda que siempre debemos crear un nuevo commit para aplicar los cambios del merge. Si Git puede resolver el conflicto hará commit automáticamente. Pero, en caso de no pueda resolverlo, debemos solucionarlo y hacer el commit.

Los archivos con conflictos por el comando git merge entran en un nuevo estado que conocemos como Unmerged. Funcionan muy parecido a los archivos en estado Unstaged, algo así como un estado intermedio entre Untracked y Unstaged, solo debemos ejecutar git add para pasarlos al área de staging y git commit para aplicar los cambios en el repositorio.

### HEAD
La cabecera o HEAD representan la rama y el commit de esa rama donde estamos trabajando. Por defecto, esta cabecera aparecerá en el último commit de nuestra rama principal. Pero podemos cambiarlo al crear una rama (git branch rama, git checkout -b rama) o movernos en el tiempo a cualquier otro commit de cualquier otra rama con los comandos (git reset id-commit, git checkout rama-o-id-commit).

### Links
https://www.toptal.com/developers/gitignore
https://code.tutsplus.com/es/tutorials/quick-tip-leveraging-the-power-of-git-stash--cms-22988
[Conectar a GitHub con SSH](https://docs.github.com/es/github/authenticating-to-github/connecting-to-github-with-ssh)
[Top 20 Git Commands With Examples](https://dzone.com/articles/top-20-git-commands-with-examples)