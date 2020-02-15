# Environment и PropertySource
## Интерфейсы Environment и PropertySource
В интерфейсе `Environment` (помимо профилей) инкапсулируются свойства, как главные элементы информации.<br/>
Свойства служат для сохранения базовой конфигурации среды выполнения приложения (папки приложения, параметры подключения к БД и т.д.)<br/>
Интерфейсы `Environment` и `PropertySource` в Spring содействуют разработчикам в доступе к разнообразной конфигурационной информации.<br/>
При такйо абстракции, все свойства системы, переменные окружения и свойства приложения обслуживаются интерфейсом `Environment`, который наполняется Spring при начальной загрузке `ApplicationContext`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 283-284_

## Environment и ConfigurableEnvironment и получение PropertySource
В `Environment` не получить `PropertySource`. В нем и в `PropertyResolver` (от которого он наследуется) определены только следующие методы
```java
public interface Environment extends PropertyResolver {
	String[] getActiveProfiles();
	String[] getDefaultProfiles();
	boolean acceptsProfiles(String... profiles);
}
public interface PropertyResolver {
	boolean containsProperty(String key);
	String getProperty(String key);
	String getProperty(String key, String defaultValue);
	@Nullable
	<T> T getProperty(String key, Class<T> targetType);
	<T> T getProperty(String key, Class<T> targetType, T defaultValue);
	String getRequiredProperty(String key) throws IllegalStateException;
	<T> T getRequiredProperty(String key, Class<T> targetType) throws IllegalStateException;
	String resolvePlaceholders(String text);
	String resolveRequiredPlaceholders(String text) throws IllegalArgumentException;
}
```
Просто интерфейс `ApplicationContext` наследуется от интерфейса `EnvironmentCapable`, который возвращает интерфейс `Environment`<br/>
Интерфейс `ConfigurableEnvironment` наследуется от `Environment` и `ConfigurablePropertyResolver` и имеет следующие методы
```java
public interface ConfigurableEnvironment extends Environment, ConfigurablePropertyResolver {
	void setActiveProfiles(String... profiles);
	void addActiveProfile(String profile);
	void setDefaultProfiles(String... profiles);
	MutablePropertySources getPropertySources();
	Map<String, Object> getSystemEnvironment();
	Map<String, Object> getSystemProperties();
	void merge(ConfigurableEnvironment parent);
}
public interface ConfigurablePropertyResolver extends PropertyResolver {
	ConfigurableConversionService getConversionService();
	void setConversionService(ConfigurableConversionService conversionService);
	void setPlaceholderPrefix(String placeholderPrefix);
	void setPlaceholderSuffix(String placeholderSuffix);
	void setValueSeparator(@Nullable String valueSeparator);
	void setIgnoreUnresolvableNestedPlaceholders(boolean ignoreUnresolvableNestedPlaceholders);
	void setRequiredProperties(String... requiredProperties);
	void validateRequiredProperties() throws MissingRequiredPropertiesException;
}
```
В интерфейсе `ConfigurableEnvironment` появляется возможность получить `MutablePropertySources`
```java
public interface ApplicationContext extends EnvironmentCapable, ListableBeanFactory, HierarchicalBeanFactory,
		MessageSource, ApplicationEventPublisher, ResourcePatternResolver {...}
```
```java
public interface EnvironmentCapable {
	Environment getEnvironment();
}
```
Но в `AbstractApplicationContext` возвращается уже конкретно `ConfigurableEnvironment`
```java
public abstract class AbstractApplicationContext extends DefaultResourceLoader
		implements ConfigurableApplicationContext {
    ...
	@Override
	public ConfigurableEnvironment getEnvironment() {
		if (this.environment == null) {
			this.environment = createEnvironment();
		}
		return this.environment;
	}
    ...
}
```
Так что, чтобы получить `PropertySource`, нужно использовать `AbstractApplicationContext`<br/>
При этом, `AbstractApplicationContext` возвращает `MutablePropertySources`, который позволяет добавить значения
```java
@Configuration
public class Launcher {
    public static void main(String[] args) {
        AbstractApplicationContext context = new AnnotationConfigApplicationContext(Launcher.class);
        ConfigurableEnvironment environment = context.getEnvironment();
        MutablePropertySources propertySources = environment.getPropertySources();
        addSomeProperty(propertySources);

        System.out.println("System.getProperty user.home = " + System.getProperty("user.home"));
        System.out.println("System.getenv PATH = " + System.getenv("PATH"));
        System.out.println("environment.getProperty user.home = " + environment.getProperty("user.home"));
        System.out.println("environment.getProperty PATH = " + environment.getProperty("PATH"));

        context.close();

        System.out.println("environment.getProperty application.home = " + environment.getProperty("application.home"));
    }

    private static void addSomeProperty(MutablePropertySources propertySources) {
        Map<String, Object> appMap = new HashMap<>();
        appMap.put("application.home", "application_home");
        propertySources.addLast(new MapPropertySource("knowledgeBase_MAP", appMap));
    }
}
```
Вывод
```
System.getProperty user.home = /home/aleksei_khitev
System.getenv PATH = /home/aleksei_khitev/.local/bin:/home/aleksei_khitev/bin:/usr/share/Modules/bin:/usr/local/bin:/usr/local/sbin:/usr/bin:/usr/sbin:/var/lib/snapd/snap/bin
environment.getProperty user.home = /home/aleksei_khitev
environment.getProperty PATH = /home/aleksei_khitev/.local/bin:/home/aleksei_khitev/bin:/usr/share/Modules/bin:/usr/local/bin:/usr/local/sbin:/usr/bin:/usr/sbin:/var/lib/snapd/snap/bin
environment.getProperty application.home = application_home
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 284-285_

[Назад к Spring](Spring)