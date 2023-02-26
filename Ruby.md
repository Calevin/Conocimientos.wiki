# Ruby

## singo de exclamación en metodos
```ruby
hola_mundo = "Hola ruby"
hola_mundo_fixed = hola_mundo.gsup("ruby", “mundo”)
p hola_mundo_fixed # "Hola mundo"

hola_mundo.gsup!("ruby", “mundo”)
p hola_mundo # "Hola mundo"
```

*gsup* Devuelve una copia de la cadena con todas las apariciones de patrón sustituidas por el segundo argumento

*gsub!* modifica la variable en lugar de devolver una copia


# Symbols
