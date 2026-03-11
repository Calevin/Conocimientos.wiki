# Métodos de guarda 
Al inicio del metodo agregar los metodos de guarda que lancen una excepcion con namig ensureXcase.
Por ejemplo
```java
public Response post(UserRequest userRequest) {
  try {
    // Método de guarda
    ensureRequestIsValid(userRequest):

    // Como un método no se pude negar !
    // en este caso si se niega en el nombre del mismo
    // a diferencia de los métodos booleanos donde no se recomienda 
    ensureUserDoestNotExist(userRequest):