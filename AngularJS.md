## AngularJS 1.7
* [AngularJS MVC](AngularJSMVC)
* [Компоненты AngularJS](AngularJSComponents)
* [Организация файлов, каталогов, модулей](AngularJSFilesDirsOrg)
* [Фильтрация в ng-repeat](AngularRepeatFilter)
* [End to End тесты](AngularJSE2ETests)
* [Сортировка и e2e тесты для нее](AngularJSSorting)
* [Получение данных для контроллера извне](AngularJSCOntrollerDataRecieving)
* [Вставка изображений по ссылкам из контроллера](AngularJSImagesFromController)
* [Маршрутизация](AngularJSRouting)

## Ссылка на путой проект (семя)
[angular-seed](https://github.com/angular/angular-seed)

## Сборка и запуск
```sh
npm install
npm start
```
После запуска, приложение открывается в [http://localhost:8000](http://localhost:8000)<br/>
[Источник](https://code.angularjs.org/1.7.9/docs/tutorial)

## Описание базового примера
```html
<!doctype html>
<html lang="en" ng-app>
  <head>
    <meta charset="utf-8">
    <title>My HTML File</title>
    <link rel="stylesheet" href="lib/bootstrap/dist/css/bootstrap.css" />
    <script src="lib/angular/angular.js"></script>
  </head>
  <body>

    <p>Nothing here {{'yet' + '!'}}</p>

  </body>
</html>
```
### Корневой элемент <html ng-app>
Атрибут `ng-app` показывает, что это приложение Angular, называемое `ngApp`<br/>
Используется для обозначения корня элемента приложения<br/>

### Подключение Angular-а
`<script src="lib/angular/angular.js"></script>` загружает и выполняет callback, который ищет `ngApp` и начинает bootstrapping<br/>

### Выражение в двойных фигурных скобках
В строке `Nothing here {{'yet' + '!'}}` конструкция `{{...}}` обозначает, что выражение в скобках должно быть вычисленно и подставлено в это место<br/>

### Bootstrapping
Во время bootstrapping-а:
1. создается injector
1. injector создает root scope, который будет контекстом для модели приложения
1. "компилирует" DOM начиная с корневого элемента `ngApp`, вычисляя все значения и выполняя привязки

После окончания bootstrapping-а, приложение переходит в ожидание входящих события из браузера или hhtp, которые могут изменить модель.<br/>
При изменении значений в модели, приложение отразит их за счет обновления соотвествтующих привязок<br/>
![](https://code.angularjs.org/1.7.9/docs/img/tutorial/tutorial_00.png)<br/>
[Источник](https://code.angularjs.org/1.7.9/docs/tutorial/step_00)

[Назад к TechSkills](TechSkills)