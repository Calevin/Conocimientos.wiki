
### Comandos
| Comando       | Resultado     | Info  |
|:-------------|---------------|-------|
| pwd           | Identificar directorio actual       |       |
| cd "directorio" | Cambiar directorio a       |       |
| cd - | Atajo a ultimo directorio usado       |       |

### Comandos visualizar archivos 
| Comando       | Resultado     | Info  |
|:-------------|---------------|-------|
| cat          | Muestra el contenido completo de un archivo | cat tables.txt |
| head         | Muestra las primeras lineas | |
| head - n "n" | Muestra las primeras "n" lineas | |
| tail         | Muestra las ultimas lineas | |
| tail -n "n"  | Muestra las ultimas "n" lineas | |
| tail -f "n"  | Actualiza la salida si hay cambios, se puede concatenar archivos | |
| less [archivo]  | Muestra el archivo de manera paginada | |
| grep "exp"   | Busca "exp" dentro del contenido de un archivo con Regex ||
| grep -i "exp" | Ignora case ||
| sed          | (Screem Editor) permite reemplazar una expresión por otra. ||
| awk  | sirve para trabajar con archivos de textos delimitados por comas. | |
| wc -l          | contar lineas | |
| wc -m          | contar caracteres  | |
| wc -w          | contar palabras | |

### Comando: ls
| Comando       | Resultado     | Info  |
|:---------|---------------|-------|
| ls       | Listar archivos    | |
| ls -a    | Listar TODOS los archivos  | |
| ls -l    | Muestra toda la información: usuario, grupo, permisos, tamaño, fecha y hora de creación  | |
| ls -lh   | Muestra toda la información, con tamaño en KB, MB  | |
| ls -R    | Listar archivos de todos los subdirectorios de manera recursiva  | |
| ls -t    | Ordena por fecha  | |
| ls -S    | Ordena por tamaño  | |
| ls -x    | Ordena elementos primero por nombre y después por extensión  | |
| ls -X    | Ordena los elementos primero por extensión y luego por nombre  | |


## Archivos
### Archivos Binarios
 Ejecutables, datos, no se pueden visualizar su contenido directamente

### Archivos de Texto
 Legibles, editables, (tambien son binarios)


## Editores
### VIM 
| Comando                     | Resultado     | Info  |
|:----------------------------|---------------|-------|
| vim                         | Abre el editor de VIM  | |
| vim + [archivo]             | Crea un archivo nuevo y lo abre  | |
| vim + [archivo]             | Abre ese archivo y se puede editar  | |
| i                           | Permite comenzar a escribir  | |
| ESC                         | Salir del modo escribir  | |
| :w                          | Guarda la información escrita en el archivo  | |
| :q                          | Permite salir  | |
| :qa!                        | Forza la salida  | |
| :x                          | Guardar y salir al mismo tiempo (w + q)  | |

### NANO
| Comando       | Resultado     | Info  |
|:---------|---------------|-------|
| nano                        | Abre el editor de NANO | |
| nano + un_nombre_archivo    | Crea un archivo nuevo y lo abre | |
| nano + un_archivo_ya_creado |  Abre ese archivo y se puede editar | |
| CTRL + x                    | Salir del programa | |

## Flujos
 Entrada (datos) -> Ejecución (proceso) -> Salida (información)
### Canales
| Nombre   | Canal                | Info  |
|----------|----------------------|-------|
| STDIN    | Entrada STANDAR      | < |
| STDOUT   | Salida STANDAR       | > |
| STDERR   | Salida error STANDAR | |

_nota:_ ">>" concatena al final

### Pipes 
 "_comando_ | more" pagina un resultado

## Procesos
 
| Comandos  | Resultado                      | Info  |
|-----------|--------------------------------|-------|
| comando & | Lanza el comando en background | ctrl+z | 
| fg        | vuelve el comando a foreground | | 
| ps        | Lista procesos      | |
| ps ax     | Lista todos los procesos      | |
| top       | Lista procesos top (es interactivo)      | |

## Busqueda
| Comandos          | Resultado                      | Info  |
|-------------------|--------------------------------|-------|
| updatedb          | Actualiza bd para locate       | | 
| locate [archivo]  | busca archivo       | | 
| whereis [archivo] | busca archivo       | | 
| find [archivo]    | busca archivo       | | 
| find [archivo] -user [usuario]  | busca archivo del usuario      | | 
| find -name [archivo] | busca archivo por nombre      | | 
| find -mtime +7 | archivos modificados en ese periodo de tiempo      | | 
| find [archivo] -exec [comando] | ejecuta comando sobre el resultado de la busqueda | | 

## interactuar a través de HTTP

| Comandos          | Resultado                      | Info  |
|-------------------|--------------------------------|-------|
| curl [url]        | Pedido crudo del html       | | 
| curl -v [url]     | Pedido crudo del html y el pedido http  | | 
| wget [url]        | Descarga  | | 

## Acceso remoto

| Comandos          | Resultado                      | Info  |
|-------------------|--------------------------------|-------|
| ssh [usuario] [host]       |  Secure shell        | | 

## Envio de mail
_Requiere: postfix u otro servidor de correo_
```
echo"cuerpo" | mail -s"subject" correo@host.com
```

## Variable de entorno
 Valor global a la que todo proceso tiene acceso
| Comandos          | Resultado                      | Info  |
|-------------------|--------------------------------|-------|
| echo $path        | Ver path        | | 
| export VAR=valor  | set variable para toda la sesion ||
| VAR=valor [comando] | set variable para el comando ||

## Script Bash
```bash
#!/bin/bash
echo "backup..."
NEW_DIR=temporal

if [ ! -d"~/$NEW_DIR" ]; then
   mkdir ~/$NEW_DIR
fi

cp backup_code.sh ~/$NEW_DIR/
echo "Success backup..."
```

## Tareas programadas
| Comandos          | Resultado                      | Info  |
|-------------------|--------------------------------|-------|
| sudo service atd start   | Activar at        | | 
| sudo service cron start  | Activar cron      | | 
| at [tiempo]       | Se programa ejecucion        | | 
| echo $path        | Ver path        | | 
```
.--------------- minuto (0-59)
| .------------ hora (0-23)
| | .--------- día del mes (1-31)
| | | .------ mes (1-12) o jan,feb,mar,apr,may,jun,jul… (meses en inglés)
| | | | .— día de la semana (0-6) (domingo=0 ó 7) o sun,mon,tue,wed,thu,fri,sat (días en inglés)
| | | | |
--Ejemplo
45 12 * * * echo "Hola" > saludo.txt

```
### Links
[File Permissions for WSL](https://docs.microsoft.com/en-us/windows/wsl/file-permissions)
[Automatically Configuring WSL](https://devblogs.microsoft.com/commandline/automatically-configuring-wsl/)
[WSL commands and launch configurations](https://docs.microsoft.com/en-us/windows/wsl/wsl-config)

### VER
wsl.conf
```
# Enable extra metadata options by default
[automount]
enabled = true
root = /windir/
options = "metadata,umask=22,fmask=11"
mountFsTab = false

# Enable DNS – even though these are turned on by default, we’ll specify here just to be explicit.
[network]
generateHosts = true
generateResolvConf = true
```