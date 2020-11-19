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

 @Autowired
 private MessageService messager;

 @Autowired
 private MessageServiceMock serviceMock;
```