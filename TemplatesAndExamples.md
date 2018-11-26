# Шаблоны и примеры
## Тест DB в Spring Boot
```java
import org.assertj.core.api.Assertions;
import org.junit.Rule;
import org.junit.Test;
import org.junit.rules.ExpectedException;
import org.junit.runner.RunWith;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.dao.EmptyResultDataAccessException;
import org.springframework.orm.jpa.JpaObjectRetrievalFailureException;
import org.springframework.test.context.junit4.SpringRunner;
import static org.assertj.core.api.Assertions.assertThat;

@RunWith(SpringRunner.class)
@DataJpaTest
public class ProjectRepositorySpec {
    @Inject
    private ProjectRepository projectRepository;

    @Rule
    public final ExpectedException exception = ExpectedException.none();

    @Test
    public void whenGetExistedByIdThenReturnIt() {
        final Integer id = 0;
        Project projectEntity = projectRepository.getOne(id);
        assertThat(projectEntity)
            .as("When we get by existing id, then we should get not null project.").isNotNull();
        assertThat(projectEntity.getName())
            .as("When we get by existing id, then we should get project with concrete name.")
                .isEqualTo("pro1");
        assertThat(projectEntity.getLinks().size())
                .as("When we get by existing id, then we should get correct size of links.")
                .isEqualTo(2);
    }

    @Test
    public void whenRemoveNotExistedByIdThenException() {
        final Integer id = 2;
        exception.expect(EmptyResultDataAccessException.class);
        projectRepository.deleteById(id);
    }
}
```
## Aspect (Spring)
```java
@Aspect
@Configuration
public class NavigationPanelAspect {
    @Autowired
    private ProjectService projectService;

    @Before("execution(* ru.akhitev.organizer.web.controller.*.*(..))  && args(..,model)")
    public void beforeImpl(Model model) {
        ....
    }
}
```
## JMS
### Properties
```
# jms.properties
mq.url=vm://localhost?broker.persistent=false
queue.name=bankAccountQueue
```
### Config
```java
@Configuration
@ComponentScan(basePackageClasses={JmsSender.class})
@PropertySource("classpath:jms.properties")
public class JmsSpringConfig {

    /** For taking mq server url and queue name from file jms.properties. */
    @Inject
    private Environment env;

    @Inject
    JmsListener listener;

    @Bean
    public ConnectionFactory amqConnectionFactory() {
        return new ActiveMQConnectionFactory(env.getProperty("mq.url"));
    }

    @Bean
    public ConnectionFactory connectionFactory() {
        return new CachingConnectionFactory(amqConnectionFactory());
    }

    @Bean
    public Queue destination() {
        return new ActiveMQQueue(env.getProperty("queue.name"));
    }

    @Bean
    public JmsOperations jmsTemplate() {
        JmsTemplate jmsTemplate = new JmsTemplate();
        jmsTemplate.setDefaultDestination(destination());
        jmsTemplate.setConnectionFactory(connectionFactory());
        return jmsTemplate;
    }

    @Bean
    public MessageListenerAdapter messageListenerAdapter() {
        return new MessageListenerAdapter(listener);
    }

    /** For real time messagies handling from queue. */
    @Bean
    public DefaultMessageListenerContainer messageListenerContainer() {
        DefaultMessageListenerContainer messageListenerContainer = new DefaultMessageListenerContainer();
        messageListenerContainer.setMessageListener(messageListenerAdapter());
        messageListenerContainer.setConnectionFactory(connectionFactory());
        messageListenerContainer.setDestinationName(env.getProperty("queue.name"));
        return messageListenerContainer;
    }
}
```
### Sender
```java
public interface JmsSender {
    public void send(String message);
}

@Named
public class JmsSenderImpl implements JmsSender {

    @Inject
    JmsOperations jmsTemplate;

    @Inject
    Queue destination;

    public void send(final String text) {

        this.jmsTemplate.send((session) -> {
            Message message = session.createTextMessage(text);
            message.setJMSReplyTo(destination);
            return message;
        });
    }
}
```
### Listener
```java
public interface JmsListener {
    void handleMessage(String message);
}

@Named
public class JmsListenerImpl implements JmsListener {
    private static final Logger logger = LoggerFactory.getLogger(JmsListenerImpl.class);

    @Override
    public void handleMessage(String message) {
        logger.info("Received: " + message);
    }
}
```

## Execuer Service
```java
ExecutorService executor = Executors.newFixedThreadPool(Integer.valueOf(env.getProperty("thread.pull.size")));
executor.submit(() -> {
    ...
});
```