# Диаграммы С4
C4 расшифорвывается, как [Context, Container, Component and Code](https://c4model.com/)
## Контекстная диаграмма в С4
Контекстная диаграмма позволяет сконцентрироваться на

* пользователях системы (внешние/внутренние, разные роли и т.д.)
* внешних системах (откуда берет данные система и куда их кладет)

### Как рисовать
* Определите пользователей.
* Определите внешние системы.
* Создайте единый прямоугольник, изображающий вашу систему.
* Добавьте связи между системой, пользователями и внешними системами.
* Напишите содержательные комментарии по каждому компоненту.

## Диаграмма контейнеров в C4
**Контейнер** — это любой развертываемый объект или хранилище данных с точки зрения C4<br/>
К примеру, мобильное приложение, сайт, виртуалка, докер-контейнер, БД, хранилище объектов.<br/>
### Как рисовать
* Определите список сущностей: микросервисы, хранилища, внешние сервисы.
* Поместите их на диаграмму.
* Добавьте комментарии о назначении каждого компонента и технологии, которую он реализует.
* Добавьте соединения со стрелками.
* Добавьте значимые метки к каждой стрелке.
* Подберите цвет схемы.
* Создайте легенду.

![](%3CmxGraphModel%3E%3Croot%3E%3CmxCell%20id%3D%220%22%2F%3E%3CmxCell%20id%3D%221%22%20parent%3D%220%22%2F%3E%3CmxCell%20id%3D%222%22%20value%3D%22Status%26lt%3Bbr%26gt%3BMessage%20Queue%22%20style%3D%22shape%3Dimage%3Bhtml%3D1%3BverticalAlign%3Dtop%3BverticalLabelPosition%3Dbottom%3BlabelBackgroundColor%3D%23ffffff%3BimageAspect%3D0%3Baspect%3Dfixed%3Bimage%3Dhttps%3A%2F%2Fcdn4.iconfinder.com%2Fdata%2Ficons%2Fweb-ui-color%2F128%2FMenu2-128.png%22%20vertex%3D%221%22%20parent%3D%221%22%3E%3CmxGeometry%20x%3D%22400%22%20y%3D%22320%22%20width%3D%2280%22%20height%3D%2280%22%20as%3D%22geometry%22%2F%3E%3C%2FmxCell%3E%3C%2Froot%3E%3C%2FmxGraphModel%3E)

![](https://github.com/aleksei-khitev/knowledge_base/blob/master/architecture/status_reader_c4.png)<br/>
[Источник](https://habr.com/ru/company/epam_systems/blog/538018/)

[Назад к TechSkills](TechSkills)