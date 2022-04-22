### Excluir archivo
```
git update-index --assume-unchanged tests.sh
```

### Undo de la operación
```
git update-index --no-assume-unchanged tests.sh
```

### Listar archivos excluidos
```
git ls-files -v|grep '^h'
```