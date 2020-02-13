# События в приложениях
## ApplicationEvent, ApplicationListener<T>
`ApplicationContext` может выступать в роли посредника при публикации и получении сообщений (в отличии от `BeanFactory`)<br/>
Событие представлено классом, производным от `ApplicationEvent`, который, в свою очередь, являетя производным от `java.util.EventObject`<br/>
Любой компонент Spring Bean может принимать события, реализовав `ApplicationListener<T>`. В `ApplicationListener` определен единственный метод `onApplicationEvent()`
```java
@FunctionalInterface
public interface ApplicationListener<E extends ApplicationEvent> extends EventListener {
	void onApplicationEvent(E event);
}
```
Публикующий компонент должен быть `ApplicationContextAware`, так как `ApplicationContext` который расширяет `ApplicationEventPublisher`
```java
public interface ApplicationContext extends EnvironmentCapable, ListableBeanFactory, HierarchicalBeanFactory,
		MessageSource, ApplicationEventPublisher, ResourcePatternResolver {
...
```
Отправка сообщения осуществляется через метод `ApplicationEventPublisher.publishEvent()`
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 255_

[Назад к Spring](Spring)