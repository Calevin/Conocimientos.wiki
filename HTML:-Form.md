## Labels e Input
 Asociando la etiqueta al campo usando los atributos for y name
```html
<label for="nombre">Nombre:</label>
<input type="text" name="nombre" />
```

## Listas desplegables
* ```<select>```: listas desplegables 
* ```<option>```: opciones
* ```<optgroup>```: Agrupamiento de opciones

```html
<select name="provincia">
    <optgroup label="Aragon">
        <option value="Z">Zaragoza</option>
        <option>Huesca</option>
        <option selected>Teruel</option>
    </optgroup>

</select>
```

## Áreas de Texto
Son campos de formulario para meter texto largos. Tienen dos atributos interesantes.

* rows: para indicar el número de filas que tiene el campo.
* cols: para indicar el número de columnas que tiene el campo.
```html
<textarea cols="10" rows="10">
    Lorem ipsum dolor sit amet consectetur adipisicing elit.
</textarea>

```
