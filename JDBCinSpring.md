# JDBC в Spring
* [Простое (низкоуровневое без Spring) DAO](PlainDAO)
* [DataSource: настройка, простое использование, втроенная БД и включение в DAO](DataSource)
* [JdbcTemplate](JdbcTemplate)
* [Классы, моделирующие операции в JDBC (MappingSqlQuery, SqlUpdate...)](JdbcOpsModellingClasses)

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

## Обработка исключений
В Spring рекомендуется использовать unchecked-исключения, а не checked, и поэтому требуется каой-то механизм преобразования `SQLException` в исключения, возникающие в runtime в модуле Spring JDBC.<br/>
В Spring предоставляется стандартная реализация интерфейса `SQLExceptionTranslator`, которая берет на себя обязанности по преобразованию обобщенных кодов ошибок, появляющихся при обработке запросов, в исключения, возникающие в модулеSpring JDBC.<br/>
Как правило, этой стандартной реализации достаточно, но ее можно расширить, указав новую реализацию интерфейса `SQLExceptionTranslator` для применения в `JdbcTemplate`<br/>
[Пример](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/jdbc_spring/custom_sql_exception_translator)
```java
public class MySQLErrorCodesTranslator extends SQLErrorCodeSQLExceptionTranslator {
    @Override
    protected DataAccessException customTranslate(String task, String sql, SQLException sqlEx) {
        if (sqlEx.getErrorCode() == -12345) {
            return new DeadlockLoserDataAccessException(task, sqlEx);
        }
        return null;
    }
}
```
Преобразователь исключений нужно передать `JdbcTemplate`
```java
public class JdbcTemplateDao {
    private JdbcTemplate jdbcTemplate;

    public JdbcTemplateDao(DataSource dataSource) {
        JdbcTemplate jdbcTemplate = new JdbcTemplate();
        jdbcTemplate.setDataSource(dataSource);
        
        MySQLErrorCodesTranslator mySQLErrorCodesTranslator = new MySQLErrorCodesTranslator();
        mySQLErrorCodesTranslator.setDataSource(dataSource);
        
        jdbcTemplate.setExceptionTranslator(mySQLErrorCodesTranslator);
        this.jdbcTemplate = jdbcTemplate;
    }

    ...
}
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 445-447_

## Классы Spring, моделирующие операции в JDBC
| Класс | Описание |
| ----- | ------ |
| `MappingSqlQuery<T>` | Позволят заключить строку запроса вместе с методом `mapow()` в оболочку единственного класса |
| `SqlUpdate` | Позволяет заключить в свою оболочку любой SQL-оператор обновления.<br/>В нем также предоставляется немало полезных методов для привязки параметров SQl, извлечения сгенерированного ключа и т.д. |
| `SqlFunction<T>` | Позволяет вызывать хранимые в БД функции с аргументами и возвращаемым типом.<br/>Имеется также `StoredProcedure` помогающий вызывать хранимые процедуры |
| Классы JDBC DAO | Представляют объекты DAO и устанавливаются с помощью аннотаций |

_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 459_

## @Repository
`@Repository` - одна из разновидносте `@Component`, предназначенная для определения компонентов Spring Bean, выполняющих операции над БД.<br/>
Эта аннотация указыват на то, что снабженный ею класс представляет собой информационное хранилище, первоначально определенное как "механизм инкапсуляции поведения при сохранении, извлечении и поиске информации, эмулирующий коллекцию объектов", как поясняется в книге _Domain-Driven Design_ Эрика Эванса.<br/>
Аннотация `@Repository` предписывает Spring преобразовывать исключения, возникающие при обработке запросов SQL в более удобную для приложения иерархию исключений `DataAccessException`, поддерживаемую в Spring
```java
/**
 * Indicates that an annotated class is a "Repository", originally defined by
 * Domain-Driven Design (Evans, 2003) as "a mechanism for encapsulating storage,
 * retrieval, and search behavior which emulates a collection of objects".
 *
 * ...
 *
 * <p>A class thus annotated is eligible for Spring
 * {@link org.springframework.dao.DataAccessException DataAccessException} translation
 * when used in conjunction with a {@link
 * org.springframework.dao.annotation.PersistenceExceptionTranslationPostProcessor
 * PersistenceExceptionTranslationPostProcessor}. The annotated class is also clarified as
 * to its role in the overall application architecture for the purpose of tooling,
 * aspects, etc.
 *
 * ...
 */
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Component
public @interface Repository {

	/**
	 * The value may indicate a suggestion for a logical component name,
	 * to be turned into a Spring bean in case of an autodetected component.
	 * @return the suggested component name, if any
	 */
	String value() default "";

}
```
[Пример](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/jdbc_spring/jdbc_template_dao_repostiroy) с [тестами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/test/java/ru/akhitev/kb/spring/jdbc_spring/jdbc_template_dao_repostiroy/dao)
```java
@Repository
public class FleetUnitDao implements InitializingBean {
    private static Logger logger = LoggerFactory.getLogger(FleetUnitDao.class);
    private JdbcTemplate jdbcTemplate;

    @Autowired
    public FleetUnitDao(DataSource dataSource) {
        jdbcTemplate = new JdbcTemplate();
        jdbcTemplate.setDataSource(dataSource);
    }
    ...
}
```
```java
@Repository
public class ShipDao implements InitializingBean {
    private NamedParameterJdbcTemplate namedParameterJdbcTemplate;

    @Autowired
    public ShipDao(DataSource dataSource) {
        this.namedParameterJdbcTemplate = new NamedParameterJdbcTemplate(dataSource);
    }
    ...
}
```
```java
@Configuration
@ComponentScan(basePackageClasses = FleetUnitDao.class)
public class DbConfig {
    private static Logger logger = LoggerFactory.getLogger(DbConfig.class);

    @Bean
    public DataSource dataSource() {
        try {
            EmbeddedDatabaseBuilder builder = new EmbeddedDatabaseBuilder();
            return builder.setType(EmbeddedDatabaseType.H2)
                    .addScripts("spring/jdbc_spring/data_source_embeded/schema.sql", "spring/jdbc_spring/data_source_embeded/data.sql")
                    .build();
        } catch (Exception e) {
            logger.error("", e);
            return null;
        }
    }
}
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 460_

## MappingSqlQuery
Для моделирования операций запросов в Spring предоставляется `MappingSqlQuery<T>`.<br/>
По существу, экземпляр класса `MappingSqlQuery<T>` конструируется с помощью `DataSource`, а затем реализуется с помощью `DataSource` и строки запроса, а затем реализуется метод `mapRow()` дл преобразования каждой записи `ResultSet` в объект предметной области.<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 462_

[Назад к Spring](Spring)