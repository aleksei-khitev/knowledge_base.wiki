# JDBC в Spring
* [Простое (низкоуровневое без Spring) DAO](PlainDAO)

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
`DriverManagerDataSource` не поддерживает пул соединений с БД, поэтому непригоден ни для каких целей, кроме тестирования.<br/>

[Назад к Spring](Spring)