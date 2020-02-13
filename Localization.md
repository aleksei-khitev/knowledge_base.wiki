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
```xml
<bean id="messageSource"
      class="org.springframework.context.support.ResourceBundleMessageSource"
      p:basenames-ref="basenames" />

<util:list id="basenames">
    <value>ships</value>
    <value>messages</value>
</util:list>
```
Класс `ResourceBundle` на языке Java, применяемый в реализации `ResourceBundleMessageSource`, оперирует файлами `properties`, распознаваемых по базовым именам.<br/>
Еслитребуется найти сообщение для конкретных региональных настроек, в реализации `ResourceBundle` осуществляет поиск файла, имя которого состоит из базового имени и имени региональных настроек<br/>
К примеру для `ships` есть файлы `ships_en.properties` и `ships_ru_RU.properties`
```properties
# В messages_en.properties
arrived={0} has arrived
departure={0} has departed to {1}

# В ships_en.properties
isd=Imperial Star Destroyer
vsd=Victory Star Destroyer
```
```java
System.out.println(context.getMessage("isd", null, english));
System.out.println(context.getMessage("isd", null, russian));

System.out.println(context.getMessage("arrived", new Object[]{"Devastator"}, english));
System.out.println(context.getMessage("departure", new Object[]{"Devastator", "Tatooine"}, english));

System.out.println(context.getMessage("arrived", new Object[]{"Опустошитель"}, russian));
System.out.println(context.getMessage("departure", new Object[]{"Опустошитель", "Татуин"}, russian));
```
Вывод
```
Imperial Star Destroyer
ÐÐ²ÐµÐ·Ð´Ð½ÑÐ¹ ÑÐ°Ð·ÑÑÑÐ¸ÑÐµÐ»Ñ ÐÐ¼Ð¿ÐµÑÐ¸Ð°Ð»
Devastator has arrived
Devastator has departed to Tatooine
Опустошитель Ð¿ÑÐ¸Ð±ÑÐ»
Опустошитель Ð¾ÑÐ¿ÑÐ°Ð²Ð¸Ð»ÑÑ Ð½Ð° Татуин
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 251-253_

## Перегруженные версии метода getMessage() у MessageSource
| Метод | Описание |
| --- | --- |
|`getMessage(String, Object[], Locale)`|Стандартная версия.<br/>Первый аргумент - ключ сообщения<br/>Второй - массив типа `Object[]`Б предназначенный для того, чтобы хранить замены в сообщении<br/>последний аргумент - `Locale`, по которому становится понятно, в какой файл нужно использовать|
|`getMessage(String, Object[], String, Locale)`|третий аргумент - значение по умолчанию на случай, если ключ 
отсутствует в региональных настройках|
|`getMessage(MessageSourceResolvable, String, Locale)`|`MessageSourceResolvable` рассмотрен отдельно|

_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 253-254_

[Назад к Spring](Spring)