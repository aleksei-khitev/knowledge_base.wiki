# DTD
## Определение DTD внутри XML
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE project [
        <!ELEMENT project (id,name)>
        <!ELEMENT id (#PCDATA)>
        <!ELEMENT name (#PCDATA)>
        ]>
<?xml-stylesheet type="text/xsl" href="ticket_catalog_list.xsl"?>
<project>
    <id>1</id>
    <name>IT Organizer</name>
</project>
```
[Пример](https://github.com/aleksei-khitev/knowledge_base/blob/e01db867754244b97f4288af73cc6087c1f5e6fc/xslt/dtd/data.xml)<br/>
Определение должно быть заключено в `<!DOCTYPE>`<br/>
Приведенный DTD описывает, что:
* `!DOCTYPE project [...]` - конренвым элементом является элемент `project`
* `!ELEMENT project (id,name)` - элемент `project` должен содержать два элемента `id`, `name`
* `!ELEMENT id (#PCDATA)` и `!ELEMENT name (#PCDATA)` являются элементами типа `PCDATA`

[Источник](https://www.w3schools.com/xml/xml_dtd_intro.asp)
## определение DTD во внешнем файле
```dtd
<!ELEMENT project (id,name)>
<!ELEMENT id (#PCDATA)>
<!ELEMENT name (#PCDATA)>
```
[data.dtd](https://github.com/aleksei-khitev/knowledge_base/blob/76551c2cb34fc0b13b0317be2dda9ad47c116f70/xslt/dtd/data.dtd)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE project SYSTEM "data.dtd">
<?xml-stylesheet type="text/xsl" href="ticket_catalog_list.xsl"?>
<project>
    <id>1</id>
    <name>IT Organizer</name>
</project>
```
[data.xml](https://github.com/aleksei-khitev/knowledge_base/blob/76551c2cb34fc0b13b0317be2dda9ad47c116f70/xslt/dtd/data.xml)<br/>
[Источник](https://www.w3schools.com/xml/xml_dtd_intro.asp)

## Блоки документа XML
**ELEMENT**<br/>
Примеры: `<project>`, `<id>`<br/>
**ATTRIBUTE**<br/>
Примеры: `db_id` в `<ticket db_id="1">`<br/>
**ENTITY**
Символы, которые пришлось закодировать, так как они используются в XML
| | |
| --- | --- |
| `&lt;` | `<` |
| `&gt;` | `>` |
| `&amp;` | `&` |
| `&quot;` | `"` |
| `&apos;` | `'` |

**PCDATA**<br/>
Тест, который обрабатывается парсером. Он обрабатывается парсером на предмет entity и прочего<br/>
**CDATA**<br/>
Тест, который не обрабатывается парсером. Теги и entity не будут обработаны<br/>
[Источник](https://www.w3schools.com/xml/xml_dtd_building.asp)

## ELEMENT
Объявлется в общем случае так
```dtd
<!ELEMENT element-name category>
```
или так
```dtd
<!ELEMENT element-name (element-content)> 
```
### Пустой элемент
```dtd
<!ELEMENT element-name EMPTY>
```
Пример
```dtd
<!ELEMENT br EMPTY>
```
```xml
<br />
```
### С определенным типом
```dtd
<!ELEMENT element-name EMPTY>
```
Пример
```dtd
<!ELEMENT element-name (#PCDATA)>
```
### С любым содержимым
```dtd
<!ELEMENT element-name ANY>
```
### С дочерними элементами
```dtd
<!ELEMENT element-name (child1)>
```
или
```dtd
<!ELEMENT element-name (child1,child2,...)>
```
#### С только одним экземпляром дочернего элемента
```dtd
<!ELEMENT element-name (child-name)>
```
#### С минимум одним экземпляром дочернего элемента
```dtd
<!ELEMENT element-name (child-name+)>
```
#### С нулем или более эземпляров дочернего элемента
```dtd
<!ELEMENT element-name (child-name*)>
```
#### С нулем или одним эземпляров дочернего элемента
```dtd
<!ELEMENT element-name (child-name?)>
```
### Или с одним или с другим дочерним элементом
```dtd
<!ELEMENT note (to,from,header,(message|body))> 
```
### Смешанный набор дочерниъ элементов
В этом примере, ноль или более экземпляров этих элементов
```dtd
<!ELEMENT note (#PCDATA|to|from|header|message)*> 
```
[Источник](https://www.w3schools.com/xml/xml_dtd_elements.asp)

[Назад к TechSkills](TechSkills)