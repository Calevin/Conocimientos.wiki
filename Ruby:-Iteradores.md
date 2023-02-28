En Ruby existen métodos para iterar sobre las colecciones.

Las clases Array y Hash incluyen ambas el módulo ```Enumerable```, donde están definidos estos métodos:
```ruby
a = [1, 2, 3, 4]


# El método each recibe un bloque.
# El método ejecutará nuestro bloque enviando cada objeto de la colección.
a.each do |element|
  puts element
end

# También podemos iterar sobre las parejas de un hash:
a = { a: 1, b: 2, c: 2 }

a.each do |k, v|
  puts "#{key}, #{value}"
end
```

Algunos métodos muy útiles a la hora de iterar:
```ruby
a = [1, 2, 3, 4]

a.map     # devuelve un nuevo objeto
a.map!    # modifica el objeto

a.map do |element|
 return element -1
end
# => [0, 1, 2, 3]

a.select
a.reject
a.each_with_object
```