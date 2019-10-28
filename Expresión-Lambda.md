### ¿Qué es?

  Es esencialmente una función sin nombre, representa el método abstracto de una interfaz funcional. Una característica única de las interfaces funcionales es que pueden ser instanciadas usando "lambdas"
```Java
(argumentos) -> 
{
    //cuerpo de la expresión lambda
}
```


### Contexto en los que se puede usar una lambda

* Como asignación de una referencia al tipo

```Java
Sumador implementacionSumador = (a, b) -> { return a+b; };
```

* Como argumento a un método

```Java
Sumador.usarSumador((x,  y)-> { return x+y;}, 5, 6);
```

* Como casting en una invocación (por ejemplo para resolver una ambigüedad)

```Java
Sumador.usarSumador((Sumador) (x,  y)-> { return x+y;}, 5, 6);
```

* Como retorno de un metodo

```Java

private Sumador crearSumador() {
    return (x,  y)-> { return x+y;};
}

Sumador.usarSumador(crearSumador(), 7 ,8);
```


### Equivalencia Implementación de Método/Expresión Lambda
```Java
public interface ActionListener{
    public void ActionPerformed(ActionEvent event);
}

JButton boton = New JButton("Boton");

//ANTES DE LAS LAMBDAS
botont.addActionListener(
    new ActionListener(){
        @Override 
        public void ActionPerformed(ActionEvent event){
            System.out.println("Click en el boton");
        }
    }
});

//CON LAMBDAS
botont.addActionListener(
 (event) -> System.out.println("Click en el boton");
);
```

### Inferencia de Tipos
Siempre y cuando sea posible, por ejemplo para una interfaz funcional donde solo se implementa el único método abstracto, los tipos de los parámetros se pueden inferir y no es necesario especificarlos.
```Java
(int a, int b) -> return a+b;

(a, b) -> return a+b;
```

### Alcance de variables
 Las expresiones Lambda pueden usar variables o parámetros definidos como constantes (final) o que sean **efectivamente constantes**.

 **efectivamente constantes:** Variable o parámetro que solo es asignado una vez, incluso si no se ha definido usando la palabra final.

_La Lambda usaría el valor pero no la variable_

### Lambdas como Método Referenciado
```Java
String::valueOf             x -> String.valueOf(x)
Object::toString            x -> x.toString()
x::toString                 () -> x.toString()
ArrayList::new              () -> new ArrayList<>()
```