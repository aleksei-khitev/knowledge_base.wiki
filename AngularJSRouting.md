# Маршрутизация
Для использования маршрутизации, нужно добавить зависимость в `package.json`
```js
{
  ...
  "dependencies": {
    "angular": "1.8.x",
    "angular-route": "1.8.x",
    "bootstrap": "3.3.x"
  },
  ...
}
```
[package.json](https://github.com/aleksei-khitev/knowledge_base/blob/master/angular/package.json)<br/>
После изменения зависимости, нужно пересобрать приложение (`npm install`)<br/>
Далее можно определить еще один модуль и контроллер для детальной информации о статусе
```js
angular.
  module('statusDetail').
  component('statusDetail', {
    template: 'Status Detail view for <span>{{$ctrl.id}}</span>',
    controller: ['$routeParams',
      function statusDetailController($routeParams) {
        this.id = $routeParams.id;
      }
    ]
  });
```
[status-detail/status-detail.component.js](https://github.com/aleksei-khitev/knowledge_base/blob/1d8ce9564e760e5134d472871dd72a4003c219eb/angular/app/status-detail/status-detail.component.js)
[Источник](https://code.angularjs.org/1.7.9/docs/tutorial/step_09)
```js
// Define the `statusDetail` module
angular.module('statusDetail', [
  'ngRoute'
]);
```
[status-detail/status-detail.module.js](https://github.com/aleksei-khitev/knowledge_base/blob/1d8ce9564e760e5134d472871dd72a4003c219eb/angular/app/status-detail/status-detail.module.js)<br/>
Следующим шагом определим, собственно конфигурацию маршрутизации
```js
angular.
    module('statusReader').
    config(['$routeProvider',
        function config($routeProvider) {
            $routeProvider.
            when('/statuses', {
                template: '<status-list></status-list>'
            }).
            when('/statuses/:id', {
                template: '<status-detail></status-detail>'
            }).
            otherwise('/statuses');
        }
    ]);
```
[app.config.js](https://github.com/aleksei-khitev/knowledge_base/blob/1d8ce9564e760e5134d472871dd72a4003c219eb/angular/app/app.config.js)<br/>

[Назад к AngularJS](AngularJS)