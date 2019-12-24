# Внедрение через метод класса
Помимо внедрени зависимостей через конструктор и метод установки, в Spring предоставляется еще одна (редко используемая) разновидность внедрения зависимостей - _внедрение через метод класса_<br/>
Существует две слабосвязанные формы такого внедрения:
* через метод поиска (введено в Spring 1.1)
* через замену метода

Для поддержки обеих форм используется библиотека **CGLIB** (библиотека способна расширять классы Java и реализовывать итерфейсы во время выполнения. https://github.com/cglib)<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 139_

## Основная причина внедрения через метод поиска
Внедрение зависимостей через метод поиска позволяет объявить в singleton'е, что ему требуется неодиночная зависимость и что он будет получать новый экземпляр неодиночного компонента Spring Beans всякий раз, когда ему приходится взаимодействовать с ним, не прибегая к реализации любого характерного для Spring интерфейса (к примеру, `ApplicationContextAware`)<br/>
К примеру, выдержка из [примера](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/lookup_method) с [ресурсами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/resources/spring/lookup_method):
```java
public class ProblematicTurboLaserTurret implements TurboLaserTurret {
    private TurboLaserShellBelt shellBelt;
...
    public void setShellBelt(TurboLaserShellBelt shellBelt) {
        this.shellBelt = shellBelt;
    }
}
```
```java
public abstract class CorrectTurboLaserTurret implements TurboLaserTurret {
    public abstract TurboLaserShellBelt getNewShellBelt();
...
}
```
```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd">
    <bean id="shellBelt" class="ru.akhitev.kb.spring.lookup_method.TurboLaserShellBelt"
          scope="prototype" />

    <bean id="problematicTurboLaser" class="ru.akhitev.kb.spring.lookup_method.ProblematicTurboLaserTurret">
        <property name="shellBelt" ref="shellBelt" />
    </bean>

    <bean id="correctTurboLaser" class="ru.akhitev.kb.spring.lookup_method.CorrectTurboLaserTurret">
        <lookup-method name="getNewShellBelt" bean="shellBelt" />
    </bean>
</beans>
```
В итоге, у `problematicTurboLaser` не меняется бин при вызове `useAllCharges()`, хоть он и прототип, а у `correctTurboLaser` меняется каждый раз
```
try ProblematicTurret
ru.akhitev.kb.spring.lookup_method.TurboLaserShellBelt@6892b3b6 was ended
ru.akhitev.kb.spring.lookup_method.TurboLaserShellBelt@6892b3b6 was ended
ru.akhitev.kb.spring.lookup_method.TurboLaserShellBelt@6892b3b6 was ended
ru.akhitev.kb.spring.lookup_method.TurboLaserShellBelt@6892b3b6 was ended
ru.akhitev.kb.spring.lookup_method.TurboLaserShellBelt@6892b3b6 was ended
try CorrectTurret
ru.akhitev.kb.spring.lookup_method.TurboLaserShellBelt@6e6f2380 was ended
ru.akhitev.kb.spring.lookup_method.TurboLaserShellBelt@76a4ebf2 was ended
ru.akhitev.kb.spring.lookup_method.TurboLaserShellBelt@2e8c1c9b was ended
ru.akhitev.kb.spring.lookup_method.TurboLaserShellBelt@53fe15ff was ended
ru.akhitev.kb.spring.lookup_method.TurboLaserShellBelt@449a4f23 was ended
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 140_

Назад к [внедрению зависимостей](SpringDI)