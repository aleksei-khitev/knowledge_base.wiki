# Конфигурирование Spring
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

## Просмотри компонентов в конфигурации Java (аналог <context:component-scan>)
Для того, чтобы найти определения компонентов Spring Beans в классах Java, придется активизировать просмотр этих компонентов.<br/>
Это делается с помощью аннотации `@ComponentScanning`<br/>
Ниже тот же пример, что и до этого с XML, только с новой аннотацией
```java
@Configuration
@ComponentScan(basePackages = "ru.akhitev.kb.spring.component_scan_xml_example.ships",
        excludeFilters = {@ComponentScan.Filter(type = FilterType.ASSIGNABLE_TYPE, classes = Victory.class) })
public class MobileGroupJavaConfig {

    public static void main(String[] args) {
        AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext(MobileGroupJavaConfig.class);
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
Пакеты для сканирования можно указать строкой `basePackages = "ru.akhitev.kb.spring.component_scan_xml_example.ships"`, а можно по классу, что надежнее (нет опечаток) `basePackageClasses = ru.akhitev.kb.spring.component_scan_xml_example.ships.MilitaryShip.class`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 104_

## Конфигурирование на Java
В случае конфига java, конфигурационный класс снабжается аннотацией `@Configuration` и содержит методы, объявляемые с аннотацией `@Bean` и вызываемые непосредственно из контейнера IoC для получения экземпляра бина.<br/>
Имя компонента будет совпадать с именем метода, применяемого для его создания.<br/>
Взято из примера ниже
```java
@Configuration
/*...*/
public class MapConfig {

    @Bean
    public LocalDateTime appLaunchDateTime() {
        return LocalDateTime.now();
    }
}
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 103_

## Сочетание конфигураций на Java и в XML
Конфигурирование в формате XML можно по разному сочетать с конфигурированием на языке Java.<br/>
К примеру, в конфигурационном классе можно испортировать определения компонентов из одного или нескольких XML-файлов, используя аннотацию `@ImportResource`<br/>
Взято из примера ниже
```java
@Configuration
@ImportResource("spring/java_config_example/beans.xml")
public class MapConfig {
    ...
}
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 104_

## Внедрение зависимостей через метод установки в XML
Для конфигурирования внедрения зависимостей чрез метод установки с помощью разметки в формате XML необходимо ввести дескрипторы `<property>` в дескриптор `<bean>` для каждого свойства, в котором должна быть внедрена зависимость<br/>
Взято из примера ниже
```xml
    <bean class="ru.akhitev.kb.spring.java_config_example.servicies.PlanetDetails"... >
        <property name="militaryDetailsService" ref="militaryDetailsService" />
        <property name="appLaunchDateTime" ref="appLaunchDateTime" />
    </bean>
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 105_

## Пространство имен p не имеет schemaLocation
Пространство имен `p` н определено в XSD-файле и существует только в ядре Spring. Поэтому XSD-файлы и не объявляются в атрибуте `schemaLocation`
```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:p="http://www.springframework.org/schema/p"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd">
```
Стоит отметить, что Idea ругается на пространство имен `p`, так как у него не тсхемы<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 106_

## Внедрение зависимостей через метод установки в XML с подключением пространства имен p
Если каркас Spring применяется с версии **2.5**, а в XML-файле конфигурации объявлено пространство имен `p`, то объявить внедрение зависимостей можно так<br/>
Взято из примера ниже
```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans ...
       xmlns:p="http://www.springframework.org/schema/p"
       ...>

    ...
    <bean name="civilDetailsService" class="ru.akhitev.kb.spring.java_config_example.servicies.CivilDetailsService" />
    <bean class="ru.akhitev.kb.spring.java_config_example.servicies.PlanetDetails"
          p:civilDetailsService-ref="civilDetailsService">
        ...
    </bean>

</beans>
```
Стоит обратить внимание, что внедрение описано в теге `<bean>`, а не в контейнере `<bean>...</bean>`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 105-106_

## Пример конфигурации Java с импортом xml, задачей через метод установки и пространство имен p
```java
class CivilDetailsService {
    int getPopulation() { return 2_000_000; }
    int getFactoryCount() { return 40; }
}
```
```java
class MilitaryDetailsService {
    int getShipCount() { return 5; }
    int getStationCount() { return 1; }
    int getTroopsCount() { return 20_000; }
}
```
```java
public class PlanetDetails {
    private static final String PLANET_INFO_TEMPLATE = "Население: %s; Заводов: %s\n" +
            "Военных станций: %s; Военных судов: %s;Сухопутных сил: %s;";
    private MilitaryDetailsService militaryDetailsService;
    private CivilDetailsService civilDetailsService;
    private LocalDateTime appLaunchDateTime;

    /* setMilitaryDetailsService, setCivilDetailsService,  setAppLaunchDateTime */

    public String planetInfo() {
        return String.format(PLANET_INFO_TEMPLATE,
                civilDetailsService.getPopulation(), civilDetailsService.getFactoryCount(),
                militaryDetailsService.getStationCount(), militaryDetailsService.getShipCount(),
                militaryDetailsService.getTroopsCount());
    }

    public String reportDateTime() {
        return appLaunchDateTime.toString();
    }
}
```
```java
@Configuration
@ImportResource("spring/java_config_example/beans.xml")
public class MapConfig {

    @Bean
    public LocalDateTime appLaunchDateTime() {
        return LocalDateTime.now();
    }
}
```
```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:p="http://www.springframework.org/schema/p"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean name="militaryDetailsService" class="ru.akhitev.kb.spring.java_config_example.servicies.MilitaryDetailsService" />
    <bean name="civilDetailsService" class="ru.akhitev.kb.spring.java_config_example.servicies.CivilDetailsService" />
    <bean class="ru.akhitev.kb.spring.java_config_example.servicies.PlanetDetails"
          p:civilDetailsService-ref="civilDetailsService">
        <property name="militaryDetailsService" ref="militaryDetailsService" />
        <property name="appLaunchDateTime" ref="appLaunchDateTime" />
    </bean>

</beans>
```
```java
public class Launcher {
    public static void main(String[] args) {
        AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext(MapConfig.class);
        PlanetDetails planetDetails = context.getBean(PlanetDetails.class);
        System.out.println(planetDetails.planetInfo());
        System.out.println(planetDetails.reportDateTime());
    }
}
```
Вывод
```
Население: 2000000; Заводов: 40
Военных станций: 1; Военных судов: 5;Сухопутных сил: 20000;
2019-11-05T09:37:04.349772
```
Стоит обратить внимание, что в бин `PlanetDetails`, определенный в xml внедрена зависимость `appLaunchDateTime`, определенная в конфигурации Java.<br/>



[Назад к Spring](Spring)