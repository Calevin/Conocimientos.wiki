Los bloques son objetos que almacenan código ruby.

Podemos enviar un bloque a un método usando la combinación ```do/end``` o ```{/}```.
Dentro de un método, ejecutamos el bloque recibido con la instrucción ```yield```. Prueba a ejecutar este ejemplo:
```ruby
def block_test
  puts 'the method'

  # block_given devuelve true si se ha enviado un bloquee al método
  yield if block_given?

  puts 'the method again!'
end

# Ejecutamos el método pasando un bloque

block_test do
  puts 'the block!'
end

# También podemos ejecutarlo con {}:

block_test { puts 'the block with {}!' }
```

Un método siempre puede recibir un bloque como último parámetro, podemos acceder a él definiendo el parámetro con el prefijo ```&```:
```ruby
def block_test(arg1, arg2, &block)
  # ...
  block.call if block_given?
  # ...
end

block_test(1, 2) { puts 'the block!'}
```

Un bloque puede recibir parámetros!
```ruby
def block_test
  yield(1)
  yield(2)
  yield(3)
end

# El parámetro recibido se escribe entre || !

block_test do |i|
  puts i
end

block_test { |i| }
```

También es posible crear un objeto bloque con la clase Proc:
```ruby
# Dos formas para hacerlo:
a = Proc.new { puts 'A!' }
a = proc { puts 'A!' }

# Y lo ejecutamos cuando queramos!
a.call

# Los lambdas son similares a los procs
b = lambda { puts 'A!' }
b = -> { puts 'A!' }
b.call
```