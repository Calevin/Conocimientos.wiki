## Ejemplo simular comportarmiento de una interface
```Java
  @Test
  public void payment_is_correct(){
    // Interface mockeada
    PaymentGateway paymentGateway = Mockito.mock(PaymentGateway.class);
    // Definicion comportamiento de retorno
    Mockito.when(paymentGateway.requestPayment(Mockito.any())
        .thenReturn(new PaymentResponse(PaymentResponse.PaymentStatus.OK));

    // Clase a probar que usa la interface
    PaymentProcessor paymentProcessor = new PaymentProcessor();
    // Test
    int amount = 1000;
    assertTrue(paymentGateway.makePayment(amount));
  }
```