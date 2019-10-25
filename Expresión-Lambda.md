### ¿Qué es?

  Es esencialmente una función sin nombre, representa el método abstracto de una interfaz funcional.
```Java
(argumentos) -> 
{
    //cuerpo de la expresión lambda
}
```

#### Equivalencia Implementación de Método/Expresión Lambda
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