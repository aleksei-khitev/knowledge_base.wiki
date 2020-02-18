# JDBC в Spring
* [Простое (низкоуровневое без Spring) DAO](PlainDAO)
* [DataSource: настройка, простое использование, втроенная БД и включение в DAO](DataSource)

## Поектный шаблон DAO
Шаблон DAO (Data Access Object) предназначен для того, чтобы отделить низкоуровневые прикладные инфтерфейсы API или операции доступа к данным от высокоуровневых сервисов бизнес-логики.<br/>
Для этог оопределены следующие компоненты:
* **Интерфейс DAO**. Определеяет стандартные операции, выполняеме над одтельным объектом или несколькими объектами модели
* **Реализция DAO**. Этокласс, в котором предоставляется конкретная реализация интерфейса DAO. Как правило в нем применяется соединение через JDBC или источник данных
* **Объекты модели или сущности**. Это результат простого преобразования POJO в запись таблицы БД

_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 442_

## Настройка logback.xml для вывода информации из Spring JDBC
На уровне протоколирования `DEBUG` модуль Spring JDBC будет выводить все основные операторы SQL, выполняемые в базе данных, чтобы стало понятно, что происходит.<br/>
Ниже приведено содержимое `logback.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <contextListener class="ch.qos.logback.classic.jul.LevelChangePropagator">
        <resetJUL>true</resetJUL>
    </contextListener>

    <appender name="console" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{5} - %msg%n</pattern>
        </encoder>
    </appender>

    <logger name="ru.akhitev.kb.spring.jdbc_spring" level="debug"/>

    <logger name="org.springframework" level="off"/>

    <root level="debug">
        <appender-ref ref="console" />
    </root>
</configuration>
```
Получение логгера в классах происходит следующим образом
```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
...
private static Logger logger = LoggerFactory.getLogger(Launcher.class);
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 425_

## Пакеты JDBC в Spring
Дл удовлетворения зависимости, нужно добавить в gradle зависимость `org.springframework:spring-jdbc:$springVersion`

| Пакет | Описание |
| ---- | ---- |
| `org.springframework.jdbc.core` | Содержит ядро для классов JDBC в Spring. Включает базовый класс JDBC, называемый `JdbcTemplate` и упрощающий программирование операций в БД через JDBC. Многочисленные подпакеты обеспечивают поддержку доступа к данным через JDBC  с более конкретными целями (к примеру `JdbcTemplate` поддерживает именованные параметры), а также существующий классы для такой поддержки |
| `org.springframework:spring-jdbc:$springVersion` | Содержит вспомогательные классы и реализации интерфейса `DataSource`, которые можно использовать для выполнения кода JDBC за пределами JEE. Многочисленные подпакеты обеспечивают поддержку встроенных БД, инициализацию БД и различные механизмы поиска информации в источнках данных |
| `org.springframework.jdbc.object` | Содержит классы, помогающие преобразовывать данные, возвращаемые из БД в объекты или списки объектов. А поскольку это простые объекты, он отключены от БД |
| `org.springframework.jdbc.support` | Наиболее важным средством в этом пакете является поддержка преобразования SQLException`. Это дает возможность Spring распознавать коды ошибок, применяемые в БД, а также преобразовывать их в исключения более высокого уровня |
| `org.springframework.jdbc.config` | Содержит классы, поддерживающие конфигурацию JDBC в контексте `ApplicationContext`. К примеру, именно в этом пакете находится обработчик пространства иен `jdbc` |

_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 433_

## Источники данных
Для управления автоматическим подключением к БД можно воспользоваться Spring, предоставив компонент Spring bean, реализующий интерфейс `javax.sql.DataSource`.
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 433_

## Отличие между DataSource и Connection
Отличие между `DataSource` и `Connection` заключается в том, что `DataSource` предоставляет реализации `Connection` и управляет ими.<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 433_

## Простейшая реализация DataSource в Spring
Простейшей реализацией `DataSource` в Spring является `org.springframework.jdbc.datasource.DriverManagerDataSource`<br/>
Судя по имени этого класса, он просто обращается к `DriverManager`<br/>
`DriverManagerDataSource` не поддерживает пул соединений с БД, поэтому непригоден ни для каких целей, кроме тестирования.
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 433_

## Пример конфигурирования DataSource в XML и в Java конфигурации
[Пример](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/jdbc_spring/data_source) с [ресурсами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/resources/spring/jdbc_spring/data_source) и с [Тестами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/test/java/ru/akhitev/kb/spring/jdbc_spring/data_source)
```xml
<context:property-placeholder location="spring/jdbc_spring/data_source/jdbc.properties" />

<bean name="dataSource"
      p:driverClassName="${jdbc.driverClassName}"
      p:url="${jdbc.url}"
      p:username="${jdbc.user_name}"
      p:password="${jdbc.password}"
      class="org.springframework.jdbc.datasource.DriverManagerDataSource">
</bean>
```
Информация о подключении обычно храниться в properties-файле, чтобы упростить сопровождение и замену в разных средах развертывания.
```properties
jdbc.driverClassName=com.mysql.cj.jdbc.Driver
jdbc.url=jdbc:mysql://localhost:3306/fleet?useSSL=true
jdbc.user_name=commander
jdbc.password=commander_123
```
Если добавить пространство имен `util`, то можно сделать немного удобнее.<br/>
```xml
<util:properties id="jdbc" location="spring/jdbc_spring/data_source/jdbc_for_utils.properties" />

<bean name="dataSource"
      p:driverClassName="#{jdbc.driverClassName}"
      p:url="#{jdbc.url}"
      p:username="#{jdbc.user_name}"
      p:password="#{jdbc.password}"
      class="org.springframework.jdbc.datasource.DriverManagerDataSource">
</bean>
```
```properties
driverClassName=com.mysql.cj.jdbc.Driver
url=jdbc:mysql://localhost:3306/fleet?useSSL=true
user_name=commander
password=commander_123
```
Таким образом, можно подставить префикс (к примеру, `jdbc`) и убрать его из properties-файла<br/>
И можно сконфигурировать на Java
```java
@Configuration
@PropertySource("spring/jdbc_spring/data_source/jdbc_for_utils.properties")
public class DbConfig {
    private static Logger logger = LoggerFactory.getLogger(DbConfig.class);
    // поля с @Value

    @Bean
    @Lazy
    public DataSource dataSource() {
        try {
            SimpleDriverDataSource dataSource
                    = new SimpleDriverDataSource();
            Class<? extends Driver> driver = (Class<? extends Driver>) Class.forName(driverClassName);
            dataSource.setDriverClass(driver);
            dataSource.setUrl(url);
            dataSource.setUsername(userName);
            dataSource.setPassword(password);
            return dataSource;
        } catch (ClassNotFoundException e) {
            logger.error("", e);
            return null;
        }
    }
}
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 433-435_

## BasicDataSource или DS от серверов JEE для производительности
В реальном приложении можно применять доступный в рамках Apache Commons класс `BasicDataSource` или класс, реализующий интерфейс DataSource на сервере JEE (Wildfly, WebSphere, GlassFish и т.д.), что позволит увеличить производительность приложния.<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 438_

## DataSource и JNDI
Если разрабатываемое приложение должно выполняться в контейнере JEE, то можно выгодно воспользоваться пулом соединений, организуеым под управлением контейнера.<br/>
Чтобы воспользоваться источником данных, ориентированным на интерфейс JNDI, придется по другому объявить `dataSource` в конфигурации.<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 439_

## Встроенная база данных
Начиная со Spring 3.0 поддерживется также встроенная база данных, которая автоматически запускается и становится доступной приложению в виде источника данных `DataSource`<br/>
[Пример](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/jdbc_spring/data_source_embeded) с [Ресурсами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/resources/spring/jdbc_spring/data_source_embeded) и с [Тестами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/test/java/ru/akhitev/kb/spring/jdbc_spring/data_source_embeded)
```xml
<jdbc:embedded-database id="dataSource" type="H2">
    <jdbc:script location="spring/jdbc_spring/data_source_embeded/schema.sql" />
    <jdbc:script location="spring/jdbc_spring/data_source_embeded/data.sql" />
</jdbc:embedded-database>
```
В приведенной xml конфигурации объявляется пространство имен `jdbc`. Затем в дескрипторе `<jdbc:embedded-database>` объявляется встроенная БД с идентификатором компонента Spring Bean. В этом дескрипторе каркасу Spring также предписывается выполнить указанные сценарии sql в том порядке, в котором они объявлены. Так что, сценарии DDL (Data Definition Language) должны быть объявлены перед DML (Data Manipulation Language)<br/>
Или в Java конфигурации. Для этого служит класс `EmbeddedDatabaseBuilder`, в котором сценарии указываются в качестве аргументов.
```java
@Configuration
public class EmbededDbConfig {
    private static Logger logger = LoggerFactory.getLogger(EmbededDbConfig.class);

    @Bean
    public DataSource dataSource() {
        try {
            EmbeddedDatabaseBuilder databaseBuilder = new EmbeddedDatabaseBuilder();
            return databaseBuilder.setType(EmbeddedDatabaseType.H2)
                    .addScripts("spring/jdbc_spring/data_source_embeded/schema.sql", "spring/jdbc_spring/data_source_embeded/data.sql")
                    .build();
        } catch (Exception e) {
            logger.error("", e);
            return null;
        }
    }
}
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 440-442_

### Пример DAO с использованием DataSource
В качестве простой реализации этого интерфейса вводим сначала свойство `dataSource` в класс DAO и работа с драйвером и созданием коннекта заменяется на использование `dataSource`<br/>
[Пример](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/jdbc_spring/data_source_dao) c [тестом](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/test/java/ru/akhitev/kb/spring/jdbc_spring/data_source_dao)<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 443_

[Назад к Spring](Spring)