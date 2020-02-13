# Интернационализация
## MessageSource и ApplicationContext
Spring поддерживает интернационализацию (сокращенно i18n)<br/>
Через интерфейс `MessageSource` приложение может получать доступ к строковым ресурсам, называемым _сообщениями_ и хранящимися на разных языках.<br/>
Для каждого поддерживаемого языка предоставляется списоксообщений с ключами соответствия на других языках.<br/>
И хотя интерфейс `ApplicationContext` не нужен для применения интерфейса `MessageSource`, он все же расширяет `MessageSource` и специально поддерживает загрузку сообщений, а также их доступность в рабочей среде
```java
public interface ApplicationContext extends EnvironmentCapable, ListableBeanFactory, HierarchicalBeanFactory,
		MessageSource, ApplicationEventPublisher, ResourcePatternResolver {
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 250_

## Реализации MessageSource
В Spring предоставляются следующие реализации интерфейса `MessageSource`:
* `ApplicationContext`
* `ResourceBundleMessageSource`. Реализация загружает сообщения с помощью `ResourceBundle` на Java
* `ReloadableResourceBundleMessageSource`. Реализация такая же, хотя и поддерживает запланированную перезагрузку базовых исходных файлов
* `StatisMessageSource`. Реализация не должна применяться в рабочем приложении, посколько не подлежит внешнему конфигурированию.

_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 251_

## Использование MessageSource
Чтоы выгодно воспользоватья поддержкой интерфейса `MessageSource`, предоставляемой в контексте `ApplicatioContext`, в конфигурации должен быть определен компонент Spring Bean `MessageSource` с именем `messageSource`<br/>
[Примеру]() с [ресурсами]()
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 251_

[Назад к Spring](Spring)