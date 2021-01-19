## Ejemplo simular comportarmiento de una interface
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

    // Test
    assertTrue(paymentGateway.makePayment(1000));
  }
```