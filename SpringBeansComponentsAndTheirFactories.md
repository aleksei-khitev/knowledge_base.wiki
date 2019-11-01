# Конпоненты Spring Beans и их фабрики
## BeanFactory
Ядром контейнера внедрения зависимостей в Spring служит интерфейс `BeanFactory`, который отвечает за управление компонентами Spring Beans, в том числе их зависимостями и жизненными циклами<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 91_

## Можно обойтись BeanFactory в простых случаях
Если в приложении требуется лишь поддержка зависимостей, то с контейнером внедрения зависимостей в Spring можно взаимодействовать через интерфейс `BeanFactory`, и сконфигурировать его на основании сведений о компонентах Spring Beans и зависимостях.<br/>
```java
public interface BeanFactory {
    Object getBean(String name) throws BeansException;
    <T> T getBean(String name, @Nullable Class<T> requiredType) throws BeansException;
    Object getBean(String name, Object... args) throws BeansException;
    <T> T getBean(Class<T> requiredType) throws BeansException;
    <T> T getBean(Class<T> requiredType, Object... args) throws BeansException;
    boolean containsBean(String name);
    boolean isSingleton(String name) throws NoSuchBeanDefinitionException;
    boolean isPrototype(String name) throws NoSuchBeanDefinitionException;
    boolean isTypeMatch(String name, ResolvableType typeToMatch) throws NoSuchBeanDefinitionException;
    boolean isTypeMatch(String name, @Nullable Class<?> typeToMatch) throws NoSuchBeanDefinitionException;
    Class<?> getType(String name) throws NoSuchBeanDefinitionException;
    String[] getAliases(String name);
}
```
Как только это будет сделано, компоненты Spring Beans могут быть доступны в приложении через интерфейс `BeanFactory` для последующей обработки.<br/>
Несмотря на то, что `BeanFactory` можно сконфигурировать программно, более распространено внешнее конфигурирование с помощьюопределенного рода файла конфигурации.
```java
interface BountyHunter {
    String status();
}
```
```java
class BobaFet implements BountyHunter {
    private static final String STATUS_TEMPLATE = "Hunting in progress.\n" +
            "%s will be delivered. Dead or alive";
    private String target;

    BobaFet(String target) { this.target = target; }

    @Override
    public String status() { return String.format(STATUS_TEMPLATE, target); }
}
```
```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd">
    
    <bean id="Boba Fet" class="ru.akhitev.kb.spring.bean_factory_example.BobaFet" >
        <constructor-arg name="target" value="Han Solo" />
    </bean>
</beans>
```
```java
public class Agency {
    private static final String XML_CONFIG = "spring/bean-factory-example-cfg.xml";

    public static void main(String[] args) {
        DefaultListableBeanFactory factory = new DefaultListableBeanFactory();
        XmlBeanDefinitionReader beanDefinitionReader = new XmlBeanDefinitionReader(factory);
        beanDefinitionReader.loadBeanDefinitions(new ClassPathResource(XML_CONFIG));
        BountyHunter bountyHunter = factory.getBean("Boba Fet", BountyHunter.class);
        System.out.println(bountyHunter.status());
    }
}
```
Вывод
```
Hunting in progress.
Han Solo will be delivered. Dead or alive
```
В этом примере используется `DefaultListableBeanFactory` в качестве одной из двух основных реализаций интерфейса `BeanFactory`, предоставляемых в Spring, а данные типа `BeanDefinition` читаются из XML средствами класса `XmlBeanDefinitionReader`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 91-93_

## Если нужно сделать свой механизм конфигурации
Если нужно сделать свой механизм конфигурации, можно создать собственное средство чтения определений, разработав класс, расширяющий `DefaultListableBeanFactory` и реализующий интерфейс `BeanFactory`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 94_

## BeanDefinition
Внутренне конфигурация компонентов Spring Beans представлена экземплярами классов, реализующих интерфейс `BeanDefinition`<br/>
В конфигурации компонента хранятся сведения не только о самом компоненте, но и тех компонентах, от которых он зависит.<br/>
Длялюбых классов реализации `BeanFactory`, в которых также реализуется интерфейс `beanDefinitionReader`, данные типа `BeanDefinition` можно прочитать из файла конфигурации, используя
* `PropertiesBeanDefinitionReader` (для чтения файлов свойств)
* `XmlBeanDefinitionReader` (для чтения xml-конфигурации)

Если добавить в прошлый пример еще чтение `BeanDefinition`, то получится так
```java
public class Agency {
    ...
    public static void main(String[] args) {
        ...
        String bean = "Boba Fet";
        ....
        readBeanDefinition(factory, bean);
    }

    private static void readBeanDefinition(DefaultListableBeanFactory factory, String bean) {
        BeanDefinition definition = factory.getBeanDefinition(bean);
        System.out.println(definition);
    }
}
```
Вывод
```
...
Generic bean: class [ru.akhitev.kb.spring.bean_factory_example.BobaFet]; scope=; abstract=false; lazyInit=false; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; factoryBeanName=null; factoryMethodName=null; initMethodName=null; destroyMethodName=null; defined in class path resource [spring/bean_factory_example/bean-factory-example-cfg.xml]
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 92_

## Получение Spring Bean, идентификаторы, псевдонимы
Каждому компоненту Spring bean может быть назначен идентификатор, имя или что то другое.<br/>
Экземпляр можно получить и без идентификатора или имени<br/>
У каждого компонента имеется по крайней мере одно имя, но их может быть несколько (через запятую). Все имена после первого - псевдонимы<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 92_

## В ряде случаеввся подобного рода настройка производится автоматически.<br/>
Напримеру, в web-приложени эземпляр типа `ApplicationContext` будет загружаться web-контейнером во время начальной загрузки приложения с помощью класса `ContextLoaderListener', предоставляемого в Spring и объявленного в дескрипторе `web.xml`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 92_

## ApplicationContext
Интерфейс `ApplicationContext` расширяет интерфейс `BeanFactory`, дополнительно к внедрению зависимостей включает:
* транзакции
* АОП
* i18n
* обработка событий в приложениях

При разработке _рекомендуется взаимодействовать_ со Spring _через него_.<br/>
Начальная загрузка интерфейса `ApplicationContext` поддерживается в Spring посредствам ручного программирования (получение экземпляра вручную и загрузка нужной конфигурации)  или в среде web-контейнера через класс `ContextLoaderListener`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 95_

## Минимальна конфигурация XML
Для конфигурирования с помощью XMl необходимо объявить  для приложения базовое пространство имен, предоставляемое в Spring
```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd">
</beans>
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 96_

## Стереотипные аннотации
Аннотации `@Component`, `@Controller`, `@Repository`, `@Service` называют стереотипными, потому что они входят в состав пакета `org.springframework.stereotype`.<br/>
В этом пакете собраны все аннотации, применяемые для определения компонентов SpringBeans. Эти аннотации соотвествтуют также назначению определяемых компонентов.<br/>
`@Service` служит для определения служебных компонентов, которые выполняют сложные функции, предоставляя требующиеся услуги другим компонентам<br/>
`@Repository` служит для определения бинов предназначенных для сохранения и извлечения информации из базы данных<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 100_

## В стереотипных аннотацих можно задать имя SpringBean
К примеру `@Component("Agamemnon")`
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 100_

## Дескриптор <context:component-scan>
Дескриптор `<context:component-scan>` сообщает Spring о необходимости просмотра исходного кода на предмет внедряемых компонентов Spring Beans, снабженных аннотациями `@Component`, `@Controller`, `@Repository`, `@Service`, а так же поддерживающих аннотации `@Autowired` и `@Inject` в указанном пакете.<br/>
Чтобы использовать этот дескриптор, нужно добавить в xml пространство имен `context`
```xml
<beans ...
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="...
                           ...
                           http://www.springframework.org/schema/context
                           http://www.springframework.org/schema/context/spring-context.xsd">
```
В дескрипторе `<context:component-scan>` можно определить целый ряд пакетов через запятую<br/>
В дескриптор `<context:component-scan>` можно добавить фильтр для пропуска каких то классов. В качестве типа фильтрации могут выступать:
* annotation
* regex
* assignable
* aspectj
* custom

Формат выражения `expression` зависит от заданного типа
```java
public interface MilitaryShip { }
```
```java
@Component
public class Agamemnon implements MilitaryShip { }
```
```java
@Component
public class Victory implements MilitaryShip { }
```
```java
@Component
public class Rage implements MilitaryShip { }
```
```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd
                           http://www.springframework.org/schema/context
                           http://www.springframework.org/schema/context/spring-context.xsd">
    <context:component-scan
            base-package="ru.akhitev.kb.spring.component_scan_xml_example.ships">
        <context:exclude-filter type="assignable"
                                expression="ru.akhitev.kb.spring.component_scan_xml_example.ships.Victory"/>
    </context:component-scan>

</beans>
```
```java
public class MobileGroup {
    public static void main(String[] args) {
        GenericXmlApplicationContext context = new GenericXmlApplicationContext();
        context.load("classpath:spring/component_scan_xml_example/beans.xml");
        context.refresh();
        isShipIncluded(context, Agamemnon.class);
        isShipIncluded(context, Rage.class);
        isShipIncluded(context, Victory.class);
        context.close();
    }

    private static void isShipIncluded(ApplicationContext context, Class<? extends MilitaryShip> className) {
        try {
            MilitaryShip ship = context.getBean(className);
            System.out.println("Ship " + className.getSimpleName() + " is here " + ship);
        } catch (NoSuchBeanDefinitionException e) {
            System.out.println("Ship " + className.getSimpleName() + " was destroyed or need to be repaired\n" + e.getMessage());
        }
    }
}
```
Вывод
```
Ship Agamemnon is here ru.akhitev.kb.spring.component_scan_xml_example.ships.Agamemnon@821330f
Ship Rage is here ru.akhitev.kb.spring.component_scan_xml_example.ships.Rage@6f43c82
Ship Victory was destroyed or need to be repaired
No qualifying bean of type 'ru.akhitev.kb.spring.component_scan_xml_example.ships.Victory' available
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 97-98_

[Назад к Spring](Spring)