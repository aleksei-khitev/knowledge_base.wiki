# Внедрение зависимостей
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

## Указание индекса при внедрении через конструктор имея несколько аргументов и несколько конструкторов
Если у конструктора имеется несколько аргументов, а у класса - несколько конструкторов, каждый дескриптор `<constructor-arg>` придется снабдить атрибутом _индекс_, чтобы указать в сигнатуре конструктора индекс аргумента, начиная с `0`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 108_


## Внедрение зависимостей через конструктор в XML с подключением пространства имен c
Кроме пространства имен `p`, начиная со _Spring 3.1_ можно использовать пространство имен `c`
```java
package ru.akhitev.kb.spring.c_namespace;

public class MessageBeam {
    private final String message;

    public MessageBeam(String message) { this.message = message; }

    public void repeatMessage() {
        for (int i = 0; i < 10; i++) { System.out.println(message); }
    }
}
```
```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:c="http://www.springframework.org/schema/c"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean class="ru.akhitev.kb.spring.c_namespace.MessageBeam"
          c:message="SOS">
    </bean>

</beans>
```
```java
public class Launcher {
    public static void main(String[] args) {
        ApplicationContext context = new GenericXmlApplicationContext("spring/c_namespace/beans.xml");
        MessageBeam messageBeam = context.getBean(MessageBeam.class);
        messageBeam.repeatMessage();
    }
}
```
[Full example (java code)](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/c_namespace)<br/>
[Full example (resource folder)](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/resources/spring/c_namespace)
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 108_

[Назад к Spring](Spring)