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
Тут

| | |
| --- | --- |
| Root Element | `project` |
| Atomic value | `SP-198`, `logs Investigation` и т.д. |
| Items | атомарные значения или node-ы |

[Источник](https://www.w3schools.com/xml/xpath_nodes.asp)

[Назад к TechSkills](TechSkills)