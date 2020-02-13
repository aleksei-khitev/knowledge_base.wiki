# Фабрики компонентов Spring Bean
## FactoryBean
Тогда, когда нельзя просто создать компонент с помощью `new`, в Spring предоставляется интерфейс `FactoryBean`<br/>
Компонент, реализующий интерфейс `FactoryBean` выполняет функцию фабрики для других компонентов Spring Bean<br/>
Такие фабрики конфигурируются в контексте `ApplicationContext` как обычныекомпоненты Spring Bean, но когда `FactoryBean` применяется в Spring для удовлетворения запроса на внедрение зависимост, вместо возврата экземпляра компонента, реализующего `FactoryBean`, вызвается метод `FactoryBean.getObject()` и возвращается результат этого вызова<br/>
[Пример](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/life_cycle/factory_bean) с [ресурсами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/resources/spring/life_cycle/factory_bean)
```java
public class KuatShipYard implements FactoryBean<ISD> {
    // Fields and constructor

    @Override
    public ISD getObject() throws Exception {
        // Some preparation
        return new ISD();
    }

    @Override
    public Class<?> getObjectType() {
        return ISD.class;
    }
}
```
```java
public class Reinforcement {
    private ISD isd;
    // Constructor and getter
}
```
```xml
<bean id="kuatShipYard"
      c:engineFactory-ref="engineFactory"
      c:weaponFactory-ref="weaponFactory"
      c:seinarFactory-ref="seinarFactory"
      class="ru.akhitev.kb.spring.life_cycle.factory_bean.KuatShipYard" />

<bean id="reinforcement" c:isd-ref="kuatShipYard"
      class="ru.akhitev.kb.spring.life_cycle.factory_bean.Reinforcement" />
```
В конструктор `reinforcement` вставляется `kuatShipYard`, но в итоге вызывается его метод `getObject()`, который и вощзвращает `ISD`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 229_

[Назад к Управление жизненным циклом компонентов Spring Beans](SpringBeansComponentLifeCycle)