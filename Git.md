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

### Log
| Comando                          | Info                                                                                     | Categoria  |
|----------------------------------|----------------------------------------------------------------------------------------------------------|:----------:|
| git log -3                                  | Limitamos el número de commits.                                                               | LOG |
| git log -p                                  | Explica el número de líneas que se cambiaron y te muestra que se cambió en el contenido.      | LOG |
| git shortlog                                | Indica que commits ha realizado un usuario, mostrando el usuario y el titulo de sus commits.  | LOG |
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

| Comando                          | Info                                                                                     | Categoria  |
|----------------------------------|------------------------------------------------------------------------------------------|:----------:|
| git branch                      | list all branchs | BRANCHING |
| git show-branch --all           | list all branchs + info | BRANCHING |


### Conflictos
Recuerda que siempre debemos crear un nuevo commit para aplicar los cambios del merge. Si Git puede resolver el conflicto hará commit automáticamente. Pero, en caso de no pueda resolverlo, debemos solucionarlo y hacer el commit.

Los archivos con conflictos por el comando git merge entran en un nuevo estado que conocemos como Unmerged. Funcionan muy parecido a los archivos en estado Unstaged, algo así como un estado intermedio entre Untracked y Unstaged, solo debemos ejecutar git add para pasarlos al área de staging y git commit para aplicar los cambios en el repositorio.

### HEAD
La cabecera o HEAD representan la rama y el commit de esa rama donde estamos trabajando. Por defecto, esta cabecera aparecerá en el último commit de nuestra rama principal. Pero podemos cambiarlo al crear una rama (git branch rama, git checkout -b rama) o movernos en el tiempo a cualquier otro commit de cualquier otra rama con los comandos (git reset id-commit, git checkout rama-o-id-commit).

### Links
https://www.toptal.com/developers/gitignore