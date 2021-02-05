# XPath
## Node-ы
На примере xml
```xml
<project>
    <id>1</id>
    <name>IT Organizer</name>
    <tickets>
        <ticket>
            <key>SP-123</key>
            <name>Java 11 Migration</name>
            <priority>P3</priority>
            <estimation>16</estimation>
            <due_date>03.03.2021</due_date>
        </ticket>
        <ticket>
            <key>SP-145</key>
            <name>Docker Compose Introduction</name>
            <priority>P1</priority>
            <estimation>4</estimation>
        </ticket>
        <ticket>
            <key>SP-198</key>
            <name>logs Investigation</name>
            <priority>P2</priority>
            <estimation>8</estimation>
        </ticket>
    </tickets>
</project>
```
Тут:

| Название | Пояснение |
| --- | --- |
| Root Element | `project` |
| Atomic value | `SP-198`, `logs Investigation` и т.д.<br/>Не имеют дочерних или родительских элементов |
| Items | атомарные значения или node-ы |
| Parent | У `tickets` parent-ом является `project`<br/>Parent может быть только один |
| Children | У `ticket`, childern-элементами являются `estimation`, `priority`, `name` и `key`<br/>Их может быть 0, 1 или много |
| Siblings | У элемента `estimation` sibling-ами являются `priority`, `name` и `key`<br/>Братья и сетры<br/>Node-ы, у которых тот же parent, что и у текущего |
| Ancestors | У элемента `estimation`, ancestors-ами являются `ticket`, `tickets`, `project`<br/>Предок текущей node-ы, предок предка и т.д. |
| Descendants | У `tickets` descendants-ами являются `ticket`, `estimation`, `priority`, `name` и `key`<br/>Дети текущей node-ы, дети детей и т.д. |

[Источник](https://www.w3schools.com/xml/xpath_nodes.asp)

## Выбор node
| Название | Пояснение |
| --- | --- |
| `имя_node-ы` | Выбор всех node с этим именем в текущей node-е |
| `/` | Конревая node-а |
| `//` | Выбор node относительно текущей node-ы |
| `.` | Выбор текущей node-ы |
| `..` | Выбор родительской node-ы |
| `@` | Выбор атрибутов |

[Пример](https://github.com/aleksei-khitev/knowledge_base/blob/master/xslt/xpath/viewer.html)<br/>
[Источник](https://www.w3schools.com/xml/xpath_syntax.asp)

## Предикаты
| Название | Пояснение |
| --- | --- |
| `/project/tickets/ticket[1]` | Выбор первого элемента |
| `/project/tickets/ticket[last()]` | Выбор последнего элемента |
| `/project/tickets/ticket[last()-1]` | Выбор предпоследнего элемента |
| `/project/tickets/ticket[position()<3]` | Выбор элементов с позицией меньше чего то |
| `/project/tickets/ticket[@db_id]` | Выбор элементов, у которых есть атрибут `db_id` |
| `/project/tickets/ticket[@db_id=2]` | Выбор элементов, у которых атрибут `db_id` равен 2 |
| `/project/tickets/ticket[estimation>2]` | Выбор элементов, у которых дочерний элемент `estimation` со значением больше 2 |
| `/project/tickets/ticket[estimation>2]/name` | Выбор `name`-ов элементов, у которых дочерний элемент `estimation` со значением больше 2 |
```xml
<project>
    <id>1</id>
    <name>IT Organizer</name>
    <tickets>
        <ticket db_id="1">
            <key>SP-123</key>
            <name>Java 11 Migration</name>
            <priority>P3</priority>
            <estimation>16</estimation>
            <due_date>03.03.2021</due_date>
        </ticket>
        <ticket db_id="2">
            <key>SP-145</key>
            <name>Docker Compose Introduction</name>
            <priority>P1</priority>
            <estimation>4</estimation>
        </ticket>
        <ticket db_id="3">
            <key>SP-198</key>
            <name>logs Investigation</name>
            <priority>P2</priority>
            <estimation>8</estimation>
        </ticket>
    </tickets>
</project>
```
[Обновленный xml](https://github.com/aleksei-khitev/knowledge_base/blob/6c68e27ba6f48e4fa5692ade1380554259a0b6b9/xslt/xslt/data.xml)<br/>
[Пример с xpath-ами](https://github.com/aleksei-khitev/knowledge_base/blob/6c68e27ba6f48e4fa5692ade1380554259a0b6b9/xslt/xpath/viewer.html)<br/>
[Источник](https://www.w3schools.com/xml/xpath_syntax.asp)

[Назад к TechSkills](TechSkills)