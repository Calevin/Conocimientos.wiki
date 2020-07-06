# Git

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