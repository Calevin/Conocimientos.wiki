### Tests Unitarios con inyección de Spring 
```Java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(classes=MiSpringConfig.class)
public class MessageServiceInjectionTest {

 @Autowired
 private MessageService messageService;
```

### Tests Unitarios con mocks
 Debería crear un TestMiSpringConfig donde indicar que inyecte un mock

```Java
@Configuration
@ComponentScan(basePackages="com.paquetes")
public class TestMiSpringConfig {
 
 @Bean
 public MessageService messageService() {
  return new MessageServiceMock();
 }
}
```

```Java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(classes=TestMiSpringConfig.class)
public class MessageManagerTest {

 //Esta es la clase a testear, Spring le va a inyectar el mock
 @Autowired
 private MessageManager manager;

 //Necesito el mock para comprobar
 @Autowired
 private MessageServiceMock serviceMock;

 @Test
 public void testAddMessage() {
    //clase a testear
    manager.addMessage("1", "mensj uno");
    //usar el mock para confirmar
    assertEquals("1", service.getKey());
    assertEquals("mensj uno", service.getMessage());
 }
```