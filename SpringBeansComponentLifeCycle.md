# Управление жизненным циклом компонентов Spring Beans
* [Методы инициализации компонентов Spring Bean](SpringBeanInititlizingMethods)

## Моменты инициализации и уничтожения компонентов
В контексте Spring событие после *инициализации* наступает втот момент, когда завершается установка всех значений свойств компонента Spring Beansи все проверки зависимостей, сконфигуррованные для выполнения.<br/>
Событие перед *уничтожением* наступает непосредственно перед тем, как Spring приступит к уничтожению экземпляра компонента Spring Beans.<br/>
Но *для прототипа* событие перед уничтожением не будет инициализированно в каркасе Spring<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 196_

## Механизмы для обработки событий инициализации и уничтожения
В Spring предоставляются 3 механизма, которые можно применять в компоненте Spring Bean дл привязки к событиям инициализации и уничтожения. Они основаны на:<br/>
* интерфейсах
* методах
* аннотациях

Если применяется механизм, основанный на интерфейсах, то в компоненте реализуется интерфейс, характерный для инициализации или уничтожения<br/>
Если применяется механизм, основанный на методах, то в Spring  допускается указывать в конфигурации контекста имя метода, который должен быть вызван при инициализации (или при удалении).<br/>
Механизм, основанный на аннотациях предполагает применение аннотаций по спецификации JSR-250 для указания нужных методов<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 196-197_

## Жизненный цикл компонентов Spring Beans
![spring-bean-lifecycle.png](https://github.com/aleksei-khitev/knowledge_base/blob/master/spring-bean-lifecycle.png)
* сначала вызывается конструктор для создания компонента
* затем вызываются методы установки для внедрения зависимостей
* как только появляется компонент Spring Bean с внедренными зависимостями, делается запрос компонентов `BeanPostProcessor` из инфраструктуры предварительной инициализации, чтобы выяснить, требуется ли им вызвать что нибудь из данного компонента. Это специальные компоненты инфраструктуры Spring, выполняющие модификацию компонентов Spring Bean после их создания. Аннотация `@PostConstruct` регистрируется средствами `CommonAnnotationBeanPostProcessor`, и поэтому из данного компонента вызвается метод, снабженный этой аннотацией. Этот метод выполняется сразу же после построения компонента Spring Bean, но прежде вводе данного класса в действие и до фактической инициализации (до вызова `afterPropertiesSet()` и `init-method`)
* метод `afterPropertiesSet()`, определяемый в интерфейсе `InitilizingBean`, выполняется сразу после внедрения зависимостей. Этот метод вызвается из интерфейса `BeanFactory` после установки всех предоставляемых свойств компонента Spring Bean и удовлетворения требований интерфейсоув `BeanFactoryAware` и `ApplicationContextAware`
* Атрибут `init-method` вызывается в последнюю очередь, поскольку в нем фактически указан конкретный метод инициализации Spring bean

Из [примера](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/order_of_init_methods)
```java
public class Captain implements InitializingBean {
    public void init() {
        System.out.println("3. Use buff skills");
    }

    @Override
    public void afterPropertiesSet() throws Exception {
        System.out.println("2. Eat food with regeneration and stats buffs");
    }

    @PostConstruct
    public void initializing() {
        System.out.println("1. Check skills, set and weapon");
    }
}
```
Вывод
```
1. Check skills, set and weapon
2. Eat food with regeneration and stats buffs
3. Use buff skills
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 198-199, 213_

## Одни из возможных причин использования метода инициализации
Используя метод инициализации, компонент может проверить требующиесяему зависимости и сгенерировать, если потребуется, исключение или же предоставить значение по умолчанию.<br/>
Подобный проверки не могут быть вполнены в конструкторе, так как в момент вызова конструктора у Spring еще не было возможности разрешить зависимости.<br/>
Еще методы инициализации могут быть использованы, если требуется выполнить какие то действия автоматически, реагируя на свою конфигурацию<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 199_

## Недостаток метода инициализации
Единственный недостаток метода инициализации состоит в том, что он не должен принимать аргументы<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 204_

## Отложенная инициализация
Для этого можно использовать атрибут `lazy-init` в `<bean .../>` или аннотацию `@Lazy`
```xml
<bean id="unitByName" autowire="byName"
      class="ru.akhitev.kb.spring.autowire_regimes.unit.InspectionUnit"
      lazy-init="true" />
```
Из [примера](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/order_of_init_methods)
```java
@Configuration
@ComponentScan
public class Launcher {

    @Lazy
    @Bean(initMethod = "init")
    public Captain captain() { return new Captain(); }
...
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 181_

## Отложенная инициализация по умолчанию
аттрибут `default-lazy-init="true"` в дескрипторе `<beans ...></beans>` предписывает Spring получать экземпляры компонентов, определенных в файле конфигурации только при их запросе из приложения
```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:c="http://www.springframework.org/schema/c"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd"
        default-lazy-init="true">
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 203_

## init-method
Из [примера](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/init_method) с [ресурсами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/resources/spring/init_method)
```java
public class Player {
    private String role;
    private boolean ready;

    public Player(String role) throws InterruptedException {
        this.role = role;
        TimeUnit.MILLISECONDS.sleep(100);
        ready = true;
    }

    @Override
    public String toString() {
        return role + (ready ? " is ready" : " is not ready yet");
    }
}
```
```java
public class Group {
    List<Player> players;
    // set

    public void init() {
        System.out.println("Ready Check:\n------");
        players.forEach(System.out::println);
    }
}
```
```xml
<bean id="tank" class="ru.akhitev.kb.spring.init_method.players.Player" c:role="Tank" />
...

<bean id="dungeonGroup" init-method="init"
      class="ru.akhitev.kb.spring.init_method.group.Group">
   <property name="players">
       <list>
           <ref bean="tank" />
           ...
       </list>
   </property>
</bean>
```
```java
ApplicationContext context = new GenericXmlApplicationContext("spring/init_method/beans.xml");
context.getBean(Group.class);
```
Вывод
```
ApplicationContext context = new GenericXmlApplicationContext("spring/init_method/beans.xml");
context.getBean(Group.class);
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 202_

## default-init-method
Если у нескольких бинов содержат один и тот же атрибут `init-method`, конфигурацию можно упростить, задав `default-init-method` в дескрипторе `<beans>.../<beans>`<br/>
[Пример](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/default_init_method) с [ресурсами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/resources/spring/default_init_method) аналогичен примеру из init-method, с добавлением метода инициализации у игроков
```java
public class Player {
    private String role;
    private boolean ready;
    //set

    public void init() throws InterruptedException {
        System.out.println(role + " changing skills, sets and portions");
        TimeUnit.MILLISECONDS.sleep(100);
        ready = true;
        System.out.println(role + " is ready");
    }
...
}
```
```xml
...
<bean id="tank" init-method="init"
      class="ru.akhitev.kb.spring.default_init_method.players.Player" c:role="Tank" />
<bean id="heal" init-method="init"
      class="ru.akhitev.kb.spring.default_init_method.players.Player" c:role="Heal" />
<bean id="dd1" init-method="init"
      class="ru.akhitev.kb.spring.default_init_method.players.Player" c:role="Damage Dealer" />
<bean id="dd2" init-method="init"
      class="ru.akhitev.kb.spring.default_init_method.players.Player" c:role="Damage Dealer" />

<bean id="dungeonGroup" init-method="init"
...
```
Если ввести `default-init-method`, куча copy/paste'ов можно убрать
```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:c="http://www.springframework.org/schema/c"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd"
        default-lazy-init="true"
        default-init-method="init">

    <bean id="tank" class="ru.akhitev.kb.spring.default_init_method.players.Player" c:role="Tank" />
    <bean id="heal" class="ru.akhitev.kb.spring.default_init_method.players.Player" c:role="Heal" />
    <bean id="dd1" class="ru.akhitev.kb.spring.default_init_method.players.Player" c:role="Damage Dealer" />
    <bean id="dd2" class="ru.akhitev.kb.spring.default_init_method.players.Player" c:role="Damage Dealer" />

    <bean id="dungeonGroup" class="ru.akhitev.kb.spring.default_init_method.group.Group">
...
```
Вывод
```
=====
Tank changing skills, sets and portions
Tank is ready
Heal changing skills, sets and portions
Heal is ready
Damage Dealer changing skills, sets and portions
Damage Dealer is ready
Damage Dealer changing skills, sets and portions
Damage Dealer is ready
-------
Ready Check:
------
Tank is ready
Heal is ready
Damage Dealer is ready
Damage Dealer is ready
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 203_

## Интерфейс InitializingBean с методом afterPropertiesSet()
В интерфейсе `InitializingBean` определен единственный метод `afterPropertiesSet()`, который служит той же цели, что и метод инициализации, определяемый в `init-method`<br/>
Сигнатура:
```java
public interface InitializingBean {
	void afterPropertiesSet() throws Exception;
}
```
В [примере](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/initializing_bean) с [ресурсами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/resources/spring/initializing_bean) (копия примера с `default-init-method`) методы `init()` были заменены на `afterPropertiesSet()`, а компоненты стали реализовывать `InitializingBean`
```java
public class Player implements InitializingBean {
    ...
    @Override
    public void afterPropertiesSet() throws Exception {
        ...
    }
```
```java
public class Group implements InitializingBean {
    ...
    @Override
    public void afterPropertiesSet() throws Exception {
        ...
    }
```
Из xml убран `default-init-method`
```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:c="http://www.springframework.org/schema/c"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd"
        default-lazy-init="true">
...
```
Вывод
```
Tank changing skills, sets and portions
Tank is ready
Heal changing skills, sets and portions
Heal is ready
Damage Dealer changing skills, sets and portions
Damage Dealer is ready
Damage Dealer changing skills, sets and portions
Damage Dealer is ready
-------
Ready Check:
------
Tank is ready
Heal is ready
Damage Dealer is ready
Damage Dealer is ready
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 205_

## @PostConstruct по спецификации JSR-250
Достичь той же цели можно и с помощью аннотации `@PostConstruct`, определенной в спецификации JSR-250 (поддерживается с версии Spring 2.5)<br/>
**Важно:** поскольку, применяется аннотация, нужно добавить дескриптор `<context:annotation-config/>`, иначе помеченные методы вызваны не будут<br/>
Метод, помеченной этой аннотацией можно сделать приватным!<br/>
[Пример]() с [ресурсами]() является копией примера с `default-init-method`, только в нем убран атрибут ``default-init-method``, а метод инициализации аннотирован с помощью `@PostConstruct`
```java
public class Group {
    ...
    @PostConstruct
    private void initialize() {
...
```
```java
public class Player {
    ...
    @PostConstruct
    private void initialize() throws InterruptedException {
...
```
Вывод
```
Tank changing skills, sets and portions
Tank is ready
Heal changing skills, sets and portions
Heal is ready
Damage Dealer changing skills, sets and portions
Damage Dealer is ready
Damage Dealer changing skills, sets and portions
Damage Dealer is ready
-------
Ready Check:
------
Tank is ready
Heal is ready
Damage Dealer is ready
Damage Dealer is ready
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 207_

## Определение initMethod в @Bean
Еще одним способом объявить метод инициализации состоит в том, чтобы указать в аннотации `@Bean` атрибут `initMethod` вместе с именем метода<br/>
Из [примера](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/order_of_init_methods)
```java
@Configuration
@ComponentScan
public class Launcher {

    @Bean(initMethod = "init")
    public Captain captain() {
        return new Captain();
    }
```
```java
public class Captain implements InitializingBean {
    public void init() {
        System.out.println("3. Use buff skills");
    }
...
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 211_

[Назад к Spring](Spring)