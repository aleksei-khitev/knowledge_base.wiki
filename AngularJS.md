## AngularJS 1.7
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
`<script src="lib/angular/angular.js"></script>` загружает и выполняет callback, который ищет `ngApp` и загружает приложение angular<br/>

### Выражение в двойных фигурных скобках
В строке `Nothing here {{'yet' + '!'}}` конструкция `{{...}}` обозначает, что выражение в скобках должно быть вычисленно и подставлено в это место<br/>
[Источник](https://code.angularjs.org/1.7.9/docs/tutorial/step_00)

[Назад к TechSkills](TechSkills)