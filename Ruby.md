# Ruby

## singo de exclamación en metodos
```ruby
hola_mundo = "Hola ruby"
hola_mundo_fixed = hola_mundo.gsup("ruby", “mundo”)
p hola_mundo_fixed # "Hola mundo"

hola_mundo.gsup!("ruby", “mundo”)
p hola_mundo # "Hola mundo"
```

**gsup** Devuelve una copia de la cadena con todas las apariciones de patrón sustituidas por el segundo argumento

**gsub!** modifica la variable en lugar de devolver una copia


# Symbols
Los symbols son un tipo de dato especial que utiliza Ruby para declarar constantes, esto existe para evitar que se generen más objetos y por lo tanto, no generar espacio de memoria adicional.

Para declarar un símbolo se utilizan los dos puntos ```:```, ejemplo:
```ruby
color = :rojo
```