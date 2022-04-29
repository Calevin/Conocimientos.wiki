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

## Botones
Tipos:
* ```button```: Se comporta como un botón que puede estar presionado.
* ```reset```: Borra todos los datos introducidos previamente en el formulario y pone los valores por defecto.
* ```submit```: Envía los datos introducidos al destino que hemos puesto en el action del formulario.

## Agrupamiento de atributos
 Se crea con ```<fieldset>```, se compone de: 
* ```<legend>``` una etiqueta que contiene el nombre del grupo y que se mostrará en la parte de arriba.
* **controles** todos los campos que queramos meter.

NOTA: la etiqueta tiene un borde por defecto

```html
<fieldset>
    <legend>Datos Personales</legend>
    <p>
        <label for="nombre">Nombre:</label>
        <input type="text" name="nombre" placeholder="Inserta Nombre" required />
    </p>
    <p>
        <label for="apellidos">Apellidos:</label>
        <input type="text" name="apellidos" value="Pérez" readonly />
    </p>

    <p>
        <label for="provincia">Provincia</label>
        <select name="provincia">
            <optgroup label="Aragon">
                <option value="Z">Zaragoza</option>
                <option>Huesca</option>
                <option selected>Teruel</option>
            </optgroup>

        </select>
    </p>

    <p>
        <input type="submit" value="Enviar" />
    </p>
</fieldset>
```
