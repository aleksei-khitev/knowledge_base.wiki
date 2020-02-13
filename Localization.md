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

[Назад к Spring](Spring)