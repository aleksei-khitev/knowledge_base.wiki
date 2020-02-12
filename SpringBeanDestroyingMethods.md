# Методы уничтожения компонентов Spring Bean
# Уничтожение компонентов через destroySingletons
Когда применяется реализация интерфейса `ApplicationContext`, заключающая в оболочку интерфейс `DefaultListableBeanFactory` (например, `getDefaultListableBeanFactory()` из класса `GenericXmlApplicationContext`), то, вызвав метод `ConfigurableBeanFactory.destroySingletons()`, можно сообщить интерфейсу `BeanFactory`, что требуется уничтожить все одиночные экземпляры .<br/>
Обычно это делается при завершении приложения, чтобы очистить любые ресурсы, которые Spring Beans могут удерживать открытыми.<br/>
Разрешить компонентам Spring Bean получать уведомления о вызове `destroySingletons()` можно тремя способами<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 213_

[Назад к Управление жизненным циклом компонентов Spring Beans](SpringBeansComponentLifeCycle)