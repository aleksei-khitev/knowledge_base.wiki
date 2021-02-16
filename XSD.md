# XSD
XML схема описывает структура XML документа. Так же называется XML Schema Definition (XSD).<br/>
С помощью схемы можно определить:
* элементы и атрибуты, которые можно использовать в XML документе
* количество и порядок дочерних элементов
* тип элементов и атрибутов
* фиксированные и default-ные значения

В отличии от DTD является более мощным средством.
```xsd
<?xml version="1.0"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">

    <xs:element name="project">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="id" type="xs:string"/>
                <xs:element name="name" type="xs:string"/>
            </xs:sequence>
        </xs:complexType>
    </xs:element>

</xs:schema>
```
[data.xsd](https://github.com/aleksei-khitev/knowledge_base/blob/abab91b7b9c0d6e5dc32dd7f6668b9dc39d05250/xslt/xsd/data.xsd)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="data.xsd">
    <id>1</id>
    <name>IT Organizer</name>
</project>
```
[data.xml](https://github.com/aleksei-khitev/knowledge_base/blob/abab91b7b9c0d6e5dc32dd7f6668b9dc39d05250/xslt/xsd/data.xml)<br/>
[Источник](https://www.w3schools.com/xml/schema_intro.asp)

[Назад к TechSkills](TechSkills)