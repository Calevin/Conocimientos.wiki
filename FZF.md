# Instalar
```
sudo apt-get install fzf
```
## Probrar
Con el comando ```fzf``` se puede listar la lista de directorios

Con ```ctrl+R``` se puede buscar en el historial de comandos

## Ejemplo de uso en funciones
### ctrl+h para buscar y moverse a un directorio
```bash
_display_message() {
  dirtomove=$(ls -ad */ | fzf)
  cd "$dirtomove"
}

zle         -N    _display_message
bindkey  '^h'  _display_message
```

### Mejorar el ctrl+R como búsqueda inversa de comandos
```bash
_reverse_search() {
  local selected_command=$(fc -rl 1 | awk '{$1="";print substr($0,2)}' | fzf)
  LBUFFER=$selected_command
}

zle -N _reverse_search
bindkey '^r' _reverse_search
```