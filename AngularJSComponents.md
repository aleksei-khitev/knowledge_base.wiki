# Компоненты AngularJS
У простого подхода ([контроллер и использование scope-а в template-е](https://github.com/aleksei-khitev/knowledge_base/wiki/AngularJSMVC)) есть минусы:
* что если нужно переиспользовать логику где то еще. Дублирование может привести к ошибкам
* scope не является изолированным и имзенение в каком то месте может иметь side-эффект

В AngularJS используется подход, комбинирующие template и controller в изолированную и переиспользуемую единицу, называемую **компонентом**<br/>
Для каждого экземпляра компонента, AngularJS создает **изолированный scope**<br/>
![](https://code.angularjs.org/1.7.9/docs/img/tutorial/tutorial_03.png)<br/>

## Создание компонента
Для создания компонента используется метод `component()` модуля AngularJS.<br/>
Тут нужно определить имя компонента и CDO (Component Definition Object)<br/>
Имя компонента задается в camel-style (componentName), но на html оно используется в kebab-style (component-name)<br/>
В простейшем варианте CDO содержит только template и контроллер
```js
angular.
  module('statusReaderView').
  component('statusesList', {
    template:
        '<h1>Statuses</h1>' +
        '<ul>' +
          '<li ng-repeat="status in $ctrl.statuses">' +
            '<span>{{status.name}}</span>' +
            '<p>{{status.status}}</p>' +
          '</li>' +
        '</ul>',
    controller: function StatusesController() {
      this.statuses = [
        {
          name: 'Tomcat',
          status: 'Ok'
        }, {
          name: 'Free Space',
          status: '800MB'
        }, {
          name: 'Apache',
          status: 'Ok'
        }
      ];
    }
  });
```
[app/statuses.component.js](https://github.com/aleksei-khitev/knowledge_base/blob/ec6f694cc342b298ff5509bd0ea8581feab4bba9/angular/app/statuses.component.js)<br/>
Применяя `$ctrl` мы как раз и получаем к scope-у, изолированному в экземпляре контроллера<br/>
И используется он просто
```html
<!doctype html>
<html lang="en" ng-app="statusReaderView">
  <head>
    <meta charset="utf-8">
    <title>My HTML File</title>
    <link rel="stylesheet" href="lib/bootstrap/dist/css/bootstrap.css" />
    <script src="lib/angular/angular.js"></script>
    <script src="app.js"></script>
    <script src="statuses.component.js"></script>
  </head>
  <body>
  <statuses-list></statuses-list>
  </body>
</html>
```
[index.html](https://github.com/aleksei-khitev/knowledge_base/blob/ec6f694cc342b298ff5509bd0ea8581feab4bba9/angular/app/index.html)<br/>
Из app.js описание контроллера в таком случае можно спокойно удалять<br/>
[Источник](https://code.angularjs.org/1.7.9/docs/tutorial/step_03)

## Тестирование компонента
```js
describe('statusesList', function() {

  // Load the module that contains the `phoneList` component before each test
  beforeEach(module('statusReaderView'));

  // Test the controller
  describe('StatusesController', function() {

    it('should create a `phones` model with 3 phones', inject(function($componentController) {
      var ctrl = $componentController('statusesList');

      expect(ctrl.statuses.length).toBe(3);
    }));

  });

});
```
[Пример](https://github.com/aleksei-khitev/knowledge_base/blob/master/angular/app/statuses.component.spec.js)<br/>
[Источник](https://code.angularjs.org/1.7.9/docs/tutorial/step_03)

[Назад к AngularJS](AngularJS)