# JDBC в Spring
## Минимальная конфигурация grale для plain dao с логированием
```gradle
plugins {
    id 'java'
    id 'groovy'
}

group 'ru.akhitev.kb'
version '1.0-SNAPSHOT'

ext {
    mysqlVersion = '6.0.6'

    slf4jVersion = '1.7.25'
    logbackVersion = '1.2.3'

    misc = [
            slf4jJcl       : "org.slf4j:jcl-over-slf4j:$slf4jVersion",
            logback        : "ch.qos.logback:logback-classic:$logbackVersion"
    ]

    db = [
            mysql : "mysql:mysql-connector-java:$mysqlVersion"
    ]
}

sourceCompatibility = 1.8

repositories {
    mavenCentral()
}

dependencies {
    compile db.mysql
    compile misc.slf4jJcl
    compile misc.logback
}
```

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

## DriverManager
После загрузки драйвер регистрируется с помощью класса `java.sql.DriverManager`. Этот класс управляетсписком драйверов и предоставляет статические методы для установления соединения с базой данных.<br/>
В частности, метод `getConnection(...)` из `DriverManager` возвращает реализуемый драйвером интерфейс `java.sql.Connection`, позволяющий выполнять запросы в базе данных<br/>
[Пример]()
```java
public class PlainFleetUnitDao implements FleetUnitDao {
    private static Logger logger = LoggerFactory.getLogger(PlainFleetUnitDao.class);

    static {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
        } catch (ClassNotFoundException e) {
            logger.error("", e);
        }
    }

    private Connection getConnection() throws SQLException {
        return DriverManager.getConnection("jdbc:mysql://localhost:3306/fleet?useSSL=true",
                "commander", "commander_123");
    }

    private void closeConnection(Connection connection) {
        if (connection == null) return;
        try {
            connection.close();
        } catch (SQLException e) {
            logger.error("", e);
        }
    }
    ...
}
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 426_

## Соединение - дефицитный ресурс
Соединение - дефицитный ресурс, требующий немалых затрат на установление.<br/>
Как правило, база данных создает поток исполнения и порождает дочерний процесс для кажлого соединения.<br/>
Но количество параллельных соединений, как правило, ограничено, поскольку большое чило установленных соединений замедляет работу базы данных.<br/>
[Пример]()
```java
public class PlainFleetUnitDao implements FleetUnitDao {
    ...
    private Connection getConnection() throws SQLException {
        return DriverManager.getConnection("jdbc:mysql://localhost:3306/fleet?useSSL=true",
                "commander", "commander_123");
    }

    private void closeConnection(Connection connection) {
        if (connection == null) return;
        try {
            connection.close();
        } catch (SQLException e) {
            logger.error("", e);
        }
    }

    @Override
    public List<FleetUnit> findAll() {
        List<FleetUnit> result = new ArrayList<>();
        Connection connection = null;
        try {
            ...
        } catch (SQLException e) {
            logger.error("", e);
        } finally {
            closeConnection(connection);
        }
        return result;
    }
    ...
}
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 426_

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

[Назад к Spring](Spring)