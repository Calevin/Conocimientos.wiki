### Uso
 Permite usar un método con nombre como una lambda

```Java
//Lambda
 (str, c) -> str.indexOf(c)
```

```Java
//Referencia a metodo
 String::indexOf
```

### ¿Cuando se pueden usar?
 Cuando dicho método es lo único que se invoca en una expresión lambda

### Tipos de Método referenciado

* Referencia a un método estático
```Java
Collections.sort(listaPersonas, Persona::compararPorEdad);
//Equivale a 
Collections.sort(listaPersonas, (p1, p2) -> Persona.compararPorEdad(p1, p2));
```

* Referencia a un método de instancia de un objeto en particular
* Referencia a un método de instancia de un objeto arbitrario de un tipo particular
* Referencia a un método constructor