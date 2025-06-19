# Clases
## Punto (Caracteres)
* Punto ```.```: Encuentra todo lo que sea un carácter, excepto el carácter de nueva línea. 

Ejemplos:
```
"c.t" coincide con "cat", "cut", etc
"h.t" coincide con "hat", "hot", etc
"a.b" coincide con "aab", "a#b", etc
". " coincide con "a " -> Encuentra todos los caracteres que tengan un espacio subsecuente. 
```

## Dígitos
* ```/d```: (d minúscula) Encuentra todos los dígitos (número) de 0 a 9, es equivalente a poner ```[0-9]```.

```
"/d" coincide con 1, 2, 3, etc
"/d/d" coincide con 11, 22, 33, etc
```

* ```[0-9]```: Dígitos específicos
```
"[1-3]" coincide con 1, 22, 321
```

## Palabras (Word)
* ```/w```: Encuentra todos los caracteres que son parte de una palabra, tanto letras (minúsculas o mayúsculas) como números, es equivalente a poner ```[a-zA-Z0-9_]```.

Caracteres de palabras especificas:
```[0-9a-zA-Z]```: Encontrará todos los caracteres que estén del 0-9 o que sean letras mayúsculas o minúscula

```[a-zA-Z]```: Encontrará solamente las letras, tanto mayúsculas como minúsculas.

## Spaces
* ```/s```: Encuentra todos los espacios (los saltos de línea y tabuladores también son espacios)

# Agrupaciones
```(XYZ)```: Agrupa las clases X, Y y Z

# Contadores
* ```*```: cero o muchos (greedy)
* ```+```: uno o muchos (debe haber)
* ```?```: cero o uno (puede haber)

* Sintaxis ```[CLASE]{x,y} Entre x e y repeticiones de la clase
* Sintaxis ```[CLASE]{x,} Al menos x ocurrencias de la clase

# Contadores 
Tienen una cota inferior y una superior, indicando el mínimo y máximo de resultados que se quieren encontrar

Ejemplo:
```
"\d{2,10}" significa mínimo 2 y máximos 10 dígitos
```
```
"\d{3,}" significa mínimo 3 dígitos, sin limite máximo 
```

# Negar (^ = Acento circunflejo)
* ```^```: al inicio de una clase, la niega, ejemplo: ```[^0-5a-c]```
* ```\D```: Encuentra todo lo que NO sea un dígito
* ```\S```: Encuentra todo lo que NO sea un espacio
* ```\W```: Encuentra todo lo que NO sea una palabra

# Caracteres especiales:
* ```\t```: tabulador
* ```\r```: "retorno de carro"
* ```\n```: salto de linea
