# Определение bean'ов
* [Режимы автосвязывания и выбор между компонентами родственных типов](AutowiringRegimesPrimaryQualifier)

## Получение Spring Bean, идентификаторы, псевдонимы
Каждому компоненту Spring bean может быть назначен идентификатор, имя или что то другое.<br/>
Экземпляр можно получить и без идентификатора или имени<br/>
У каждого компонента имеется по крайней мере одно имя, но их может быть несколько (через запятую). Все имена после первого - псевдонимы<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 92_

## Стереотипные аннотации
Аннотации `@Component`, `@Controller`, `@Repository`, `@Service` называют стереотипными, потому что они входят в состав пакета `org.springframework.stereotype`.<br/>
В этом пакете собраны все аннотации, применяемые для определения компонентов SpringBeans. Эти аннотации соотвествтуют также назначению определяемых компонентов.<br/>
`@Service` служит для определения служебных компонентов, которые выполняют сложные функции, предоставляя требующиеся услуги другим компонентам<br/>
`@Repository` служит для определения бинов предназначенных для сохранения и извлечения информации из базы данных<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 100_

## Component и Service
По существу, применение аннотации `@Component` дает тот же самый эффект, что и аннотация `@Service`. Обе аннотации указывают Spring на то, что помеченный ими класс является кандидатом на автоматическое обнаружение.<br/>
Если компонент не выполняет никако бизнес логики, а предоставляет, к примру, конфигурацию, то его стоит пометить как `@Component`.<br/>
Если же он выполняет бизнес-логику, то это уже `@Service`<br/>
На практике, `@Service` является частным случаем `@Component`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 124_

## В стереотипных аннотацих можно задать имя Spring Bean (к примеру, @Component и @Bean)
К примеру `@Component("Agamemnon")`<br/>
Чтобы объявить псевдонимы в аннотации `@Bean`, можно воспользоватьс атрибутом `name`. Этот же атрибут используется по умолчанию.<br/>
Если аннотация `@Component` без аргументов, то по соглашению именования, имя компонента будет равно имени класса с заменой первой буквы  на строчную<br/>
аналогично для аннотации `@Bean`. Если не определено имя, то по соглашению, имя будет равно методу<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 100, 160, 162_

## Разрешение имен компонентов Spring Beans
Если в дескрипторе `<bean>` предусмотрен атрибут `id`, его значение служит в качестве имени компонента<br/>
Если `id` не указан, то Spring ищет атрибут `name`. Если он определен, то Spring использует первое имя, заданное в `name` (их может быть несколько)<br/>
Если нет ни `id`, ни `name`, то Spring пытается использовать имя класса в качестве имени компонента (если других компонентов с таким именем нет)<br/>
Если есть несколько компонентов без `id`, `name` и с одинаковым именем класса, Spring бросит `NoSuchBeanDefinitionException`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 154_

## Получение все компонентов по типу
Для получения все зарегистрированных компонентов Spring Beans по типу можно воспользоваться методом `getBeansOfType(...)` у контекста.<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 155_

## Проверки id в xml
До версии Spring 3.1 атрибут `id` был равнозначен XML-идентификации (`xsd:id`), что накладывало ограничения.<br/>
Начиная с версии Spring 3.1, для атрибута `id` применяется идентификация `xsd:string`, а следовательно прежние ограничения сняты.<br/>
Однако, Spring по-прежнему проверяет однозначность идентификатора в атрибуте `id` во всем контексте.<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 155-156_

## Несколько имен у компонентов
Компонентам Spring Beans разрешается иметь не одно, а несколько имен, разделяемых _пробелами_, _запятыми_ или _точками с запятой_<br/>
Это можно сделать вместо атрибута `id` или вместе с ним<br/>
Чтобы нзначить псевдоним, можно также воспользоваться дескриптором `<alias>`, помимо атрибута `name`<br/>
Фрагмент из [кода](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/aliases) с [ресурсами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/resources/spring/aliases)
```xml
<bean class="ru.akhitev.kb.spring.aliases.ISD" id="ISD" name="ImperialSD, Imperial_I, Imperial_Star_Destroyer" />

<bean class="ru.akhitev.kb.spring.aliases.ISD2" name="Imperial_II_SD Imperial_II Imperial_II_Star_Destroyer Imperial_2_Star_Destroyer" />

<bean class="ru.akhitev.kb.spring.aliases.ISD" id="VSD" name="VictorySD; Victory_I" />
<alias name="VSD" alias="Victory, Victory_Star_Destroyer" />
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 156_

## Извлечение списка псевдонимов у компонента
Чтобы извлечь список псевдонимов у компонента, нужно вызвать метод `getAliases(...)` у контекста<br/>
Стоит обратить внимание, что метод возвращает массив<br/>
Фрагмент из [кода](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/aliases) с [ресурсами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/resources/spring/aliases)
```java
System.out.println(Arrays.toString(context.getAliases("ISD")));
System.out.println(Arrays.toString(context.getAliases("Imperial_I")));
System.out.println(Arrays.toString(context.getAliases("VictorySD")));
```
```
[ImperialSD, Imperial_I, Imperial_Star_Destroyer]
[ISD, ImperialSD, Imperial_Star_Destroyer]
[VSD, Victory, Victory_Star_Destroyer, Victory_I]
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 157_

## Псеводнимы в @Bean
Если в `@Bean(name...)` присвоить строку, содержащую разделители (пробел, запятая, точка с запятой), то вся строка станет идентификатором, а если присвоить массив строк, то нулевой элемент станет идентификатором, а последующие - псевдонимами.<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 163_

## @AliasFor
Для поддержки псевдонимов в версии Spring 4.2 была внедрена аннотация `@AliasFor`, позволяющая объявлять псевдонимы для атрибутов большинства других аннотаций, доступных в Spring<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 163_

## @AliasFor и мета-аннотации
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 165,166_

## Область видимости Prototype
Область видимости на уровне прототипа вынуждает Spring получать новый экземпляр компонента Spring Bean всякий раз, когда он запрашивается в приложении<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 169_

## Область видимости (scope) по умолчанию
Область видимости по умолчанию - *singleton**<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 168_

## Задача области видимости с помощью @Scope
Область видимости можно изменить с помощью аннотации `@Scope`
```java
@Component("nonSingleton")
@Scope("prototype")
public class Singer {
    ...
}
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 168_

## Когда применять singleton?

* Объект без состояния
* Общий объект с состоянием только для чтенияОбщий объект с разделяемым состоянием
* Высокопроизводительные объекты с записываемым состоянием

_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 170_

## Когда стоит применять не singleton?

* Объект с записываемым состоянием
* Объекты с закрытым состоянием

_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 170_

## Другие области видимости
* **Запрос** применяется в web-приложениях. Если для построени используется Spring MVC, такой объект будет создаваться на каждый HTTP-запрос и уничтожаться по окончанию его обработки
* **Сеанс связи** применяется в web-приложениях. Если для построени используется Spring MVC, такой объект будет создаваться на каждый HTTP-сеанс и уничтожаться по окончанию его действия
* **Глобальный сеанс связи** применяется в web-приложениях, основанных на портлетах. Компоненты с такой областью видимости могут совместно применяться всеми портлетами в портальном приложении, приводимом в действие модулем Spring MVC
* **Поток исполнения** Spring получит новый экзепляр компонента Spring Bean по запросу из нового потока исполнения. А по запросу из одного и того же потока исполнения возвратит тот же самый экзепляр компонента
* **Специальная** ее можно создать, реализовав `org.springframework.beans.factory.config.Scope и зрегистрировав в Spring
`
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 171_

## Разрешение зависимостей создания компонентов Spring Beans (depends-on, @DependsOn)
В том случае, если в одном компоненте может быть получен другой компонент без автосвязывания, а через `context.getBean(...)`, получаемый компонент может быть не готов к использованию, так как для Spring такая зависимость не очевидна.<br/>
Чтобы вручную определить зависимость между компонетами Spring Beans, можно применить атрибут `depends-on="someBean"` в определении `<bean .../>` или аннотацию `@DependsOn("someBean")`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 172-174_

## Режимы втосвязывания компонентов Spring Beans

* **byName** - Spring пытается связать каждое свойство с одноименным компонентом Spring bean
* **byType** - Spring пытаетсясвязатькаждое свойство целевого компонента Spring Bean с компонентом того же самого типа
* **constructor** - действует, как `byType`, за исключением того, что зависимости внедряются в нем через конструкторы, а не методы установки. Spring пытается обнаружить совпадение с как можно большим числом аргументов в конструкторе. Так, если у компонента Spring Bean имеются 2 конструктора, причем первый из принимает `String`, а второй - `String` и `Integer`, а в контексте есть компоненты Spring Bean типа `String` и `Integer`, то Spring использует конструктор с двумя аргументами
* **default** - Spring автоматически делает выбор между `constructor` и `byType`. Если у компонента Spring Bean есть конструктор по умолчанию (без аргументов), то Spring выберет `byType`, а иначе - `constructor`
* **no** - выбирается по умолчанию

Из [примера](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/autowire_regimes) с [ресурсами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/resources/spring/autowire_regimes)
```xml
...
<bean id="unitByName" autowire="byName"
      class="ru.akhitev.kb.spring.autowire_regimes.unit.InspectionUnit"
      lazy-init="true" />

<bean id="unitByType" autowire="byType"
      class="ru.akhitev.kb.spring.autowire_regimes.unit.InspectionUnit"
      lazy-init="true" />

<bean id="unitConstructor" autowire="constructor"
      class="ru.akhitev.kb.spring.autowire_regimes.unit.InspectionUnit"
      lazy-init="true" />
...
```
```java
public class InspectionUnit {
    private TieFighter tieFighter;
    private TieInterceptor tieInterceptor;
    private TieBomber tieBomber;

    public InspectionUnit() {}

    public InspectionUnit(TieFighter tieFighter) {...}

    public InspectionUnit(TieFighter tieFighter, TieInterceptor tieInterceptor) {...}

    public InspectionUnit(TieFighter tieFighter, TieInterceptor tieInterceptor, TieBomber tieBomber) {...}

    public void setTieFighter(TieFighter tieFighter) {...}

    public void setTieInterceptor(TieInterceptor tieInterceptor) {...}

    public void setTieBomber(TieBomber tieBomber) {...}
}
```
```java
context.getBean("unitByName");
System.out.println("-----");
context.getBean("unitByType");
System.out.println("-----");
context.getBean("unitConstructor");
```
Вывод
```
set Tie Bomber
set Tie Fighter
set Tie Interceptor
-----
set Tie Bomber
set Tie Fighter
set Tie Interceptor
-----
Constructor with 3 arguments
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 175-176_

## NoSuchBeanDefinitionException, если не понятно, какой компонент одного и того же типа внедрить
Если у целевого компонента Spring Bean есть свойство `String`, а в контексте есть компонент типа `String` - все хорошо.<br/>
Если же в контексте есть несколько компоненто типа `String`, то Spring не сможет выбрать подходящий и выбросит `NoSuchBeanDefinitionException`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 176_

## Атрибут primary
Если существует 2 компонента Spring Bean родственного типа, может возникнуть проблема с внедрением зависимостей.<br/>
Одним из способов решения проблемы может быть применение аттрибута `primary` в определении `<bean .../>`
Из [примера](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/primary) с [ресурсами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/resources/spring/primary)
```java
public class OmegaDestroyer {}
```
```java
public class PatrolMission {
    private OmegaDestroyer destroyer;

    public void setDestroyer(OmegaDestroyer destroyer) {...}
}
```
```xml
<bean id="Agamemnon" class="ru.akhitev.kb.spring.primary.OmegaDestroyer" />
<bean id="Agrippa" class="ru.akhitev.kb.spring.primary.OmegaDestroyer" />

<bean id="patrol" autowire="byType" lazy-init="true"
      class="ru.akhitev.kb.spring.primary.PatrolMission"/>
```
```java
ApplicationContext context = new GenericXmlApplicationContext("spring/primary/beans.xml");
context.getBean("patrol");
```
```
Exception in thread "main" org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name 'patrol' defined in class path resource [spring/primary/beans.xml]: Unsatisfied dependency expressed through bean property 'destroyer'; nested exception is org.springframework.beans.factory.NoUniqueBeanDefinitionException: No qualifying bean of type 'ru.akhitev.kb.spring.primary.OmegaDestroyer' available: expected single matching bean but found 2: Agamemnon,Agrippa
...
```
Если добавить `primary`
```xml
<bean id="Agamemnon" class="ru.akhitev.kb.spring.primary.OmegaDestroyer" primary="true" />
<bean id="Agrippa" class="ru.akhitev.kb.spring.primary.OmegaDestroyer" />
```
Ошибка уходит
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 180-181_

## Аннотация @Primary
Из [примера](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/primary_annotation)
```java
public interface OmegaDestroyer {}
```
```java
@Component
public class Agamemnon implements OmegaDestroyer  {}
```
```java
@Component
public class Agrippa implements OmegaDestroyer {}
```
```java
@Component
public class Nemesis implements OmegaDestroyer {}
```
```java
@Component
public class PatrolMission {
    private OmegaDestroyer destroyer;

    public PatrolMission(OmegaDestroyer destroyer) {...}

    @Override
    public String toString() {
        return "PatrolMission{destroyer=" + destroyer.getClass().getSimpleName() + '}';
    }
}
```
```java
ApplicationContext context = new AnnotationConfigApplicationContext(Launcher.class);
PatrolMission mission = context.getBean(PatrolMission.class);
System.out.println(mission);
```
Вывод
```
Exception in thread "main" org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name 'patrolMission' defined in file [/development/study/knowledge_base/spring/build/classes/java/main/ru/akhitev/kb/spring/primary_annotation/PatrolMission.class]: Unsatisfied dependency expressed through constructor parameter 0; nested exception is org.springframework.beans.factory.NoUniqueBeanDefinitionException: No qualifying bean of type 'ru.akhitev.kb.spring.primary_annotation.ship.OmegaDestroyer' available: expected single matching bean but found 3: agamemnon,agrippa,nemesis
```
Аналогично примеру с xml, при добавлении аннотации `@Primary` ошибка уходит
```java
@Component
@Primary
public class Agamemnon implements OmegaDestroyer  {}
```
Вывод
```
PatrolMission{destroyer=Agamemnon}
```

## Qualifier для выбора одного из компонентов родственных типов
В [примере](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/qualifier) все аналогично предыдущему (включая аннотацию `@Primary` над Агаменоном), но внедрение компонента осуществляется с использованием `@Qualifier`
```java
@Component
@Primary
public class Agamemnon implements OmegaDestroyer {}
```
```java
@Component
public class Agrippa implements OmegaDestroyer {}
```
```java
@Component
public class PatrolMission {
    @Autowired
    @Qualifier("agrippa")
    private OmegaDestroyer destroyer;
...
```
Вывод
```
PatrolMission{destroyer=Agrippa}
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 181_

## Когда подходит автосвязывание
Автосвязывание может сэкономить время в мелких приложениях, но во многих случаях оно приводит к неудачным решениям и потере гибкости в крупных приложениях<br/>
Весь замысел Spring в том и состоит, чтобы создавать классы как угодно и позволить Spring работать с ними, а не наоборот<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 187_

## Отложенная инициализация
Для этого можно использовать атрибут `lazy-init` в `<bean .../>` или аннотацию `@Lazy`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 181_

[Назад к Spring](Spring)