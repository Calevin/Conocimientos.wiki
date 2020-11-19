### Tests Unitarios con inyección de Spring 
```Java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(classes=MiSpringConfig.class)
public class MessageServiceInjectionTest {

 @Autowired
 private MessageService messageService;
```