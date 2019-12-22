# Внедрение коллекций
## Внедрение коллекций в xml
Применить коллекцию не трудно - достаточно использовать нужный дескриптор из `<list>`, `<map>`, `<set>`, `<props>` для представления экземпляра коллекций типа `List`, `Map`, `Set`, `Properties`, а затем передать отдельные ее элементы<br/>
Фрагмент из [примера](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/collection_injecion) с [ресурсами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/resources/spring/collection_injecion)
```xml
<property name="ships">
    <map>
        <entry key="Nebulon-B 2">
            <value>6</value>
        </entry>
        ...
    </map>
</property>
<property name="capitalShips">
    <set>
        <value>Зоркий</value>
        ...
    </set>
</property>
<property name="superiorOfficers">
    <props>
        <prop key="Командир линии">Ушаков</prop>
        ...
    </props>
</property>
<property name="route">
    <list>
        <value>Марс</value>
        ...
    </list>
</property>
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 130_

## Определение элементов коллекции в xml
`<props>` принимает только строковые значения<br/>
В дескрипторах `<list>`, `<map>`, `<set>` можно использовать любой дескриптор разметки при внедрении зависимостей в свойство и даже дескриптор разметки другой коллекции<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 130_

[Назад к внедрению зависимостей](SpringDI)