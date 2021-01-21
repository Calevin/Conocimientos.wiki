## Maven
```xml
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <version>3.7.7</version>
    <scope>test</scope>
</dependency>
```
 Para usar inyección. [VER](https://www.baeldung.com/mockito-junit-5-extension) 
```xml
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-junit-jupiter</artifactId>
    <version>2.23.0</version>
    <scope>test</scope>
</dependency>	
```
## Simular comportamiento respuesta método
 Verificar estado
```Java
// Crear mock
UnaClase unMock = Mockito.mock(UnaClase.class);

// Definir comportamiento
Mockito.when(unMock.metodo()).thenReturn(10);
```

## Verificar que un método fue llamado
 Verificar comportamiento
```Java
// Crear mock
UnaClase unMock = Mockito.mock(UnaClase.class);

// Verificar cuantas veces fue llamado con determinado parametro
int unParametro = 1;
Mockito.verify(unMock , Mockito.times(1)).unMetodo(unParametro );
```

## Mock por inyección 
```Java
@ExtendWith(MockitoExtension.class)
class TestConInyeccion {
	@Mock UnaClase unMock;
```

## Ejemplos
```Java
  PaymentGateway paymentGateway;
  PaymentProcessor paymentProcessor;

  @Before
  public void setup() {
    // Interface mockeada
    PaymentGateway paymentGatewayMock = Mockito.mock(PaymentGateway.class);

    // Clase a probar que usa la interface
    PaymentProcessor paymentProcessor = new PaymentProcessor(paymentGatewayMock);
  }
 
  @Test
  public void payment_is_correct(){

    // Definicion comportamiento de retorno
    Mockito.when(paymentGatewayMock.requestPayment(Mockito.any())
        .thenReturn(new PaymentResponse(PaymentResponse.PaymentStatus.OK));

    // Test: Se comprueba que con gateway respondiendo ok la rta es true
    assertTrue(paymentGateway.makePayment(1000));
  }

  @Test
  public void payment_is_incorrect(){

    // Definicion comportamiento de retorno
    Mockito.when(paymentGatewayMock.requestPayment(Mockito.any())
        .thenReturn(new PaymentResponse(PaymentResponse.PaymentStatus.NOK));

    // Test: Se comprueba que con gateway respondiendo NO ok la rta es false
    assertFalse(paymentGateway.makePayment(1000));
  }
```