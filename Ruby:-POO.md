Forma 1
```ruby
class Persona  
  #Constructor
  def initialize(name) 
    #Variable de instancia se inicializa con el parametro en el constructor
    @name = name 
  end

  def name #Getter
    @name
  end

  def name=(name) #Setter
     @name = name
     self
  end
end
```

Forma 2
```ruby
class Persona
  # Genera getter y setter
  attr_accessor(:name)

  def initialize(name)
    @name = name
  end
end
```

Forma 3:
```ruby
#Struct declara el constructor, getters y setters
class Persona < Struct.new(:name)
end
```
Forma 4 en una linea:
```ruby
Persona = Struct.new(:name)

```
