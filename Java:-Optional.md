### Uso
```Java
// Creacion de optional vacio
Optional<String> nombreVacio = Optional.empty();

// Creacion de optional a partir de otro objeto
String nombre = "Sebastian";
Optional<String> opNombre = Optional.of(nombre);

// Comprobacion y obtencion
if(opNombre.isPresent){
  System.out.println(opNombre.get());
}

// Comprobacion y obtencion (caso mas semantico)
opNombre.ifPresent( o => {
  System.out.println(opNombre.get());
});

// Lanzamiento de exception
opNombre.orElseThrow( ArithmeticException::new) ); 

```

### Fuentes:
https://experto.dev/java-8-optional/

https://dzone.com/articles/better-api-design-with-java-8-optional?fromrel=true

https://dzone.com/articles/the-java-8-api-design-principles?fromrel=true

https://dzone.com/articles/java-optional-api-evolution

https://www.oracle.com/lad/technical-resources/articles/java/class-optional-java-se-8.html
