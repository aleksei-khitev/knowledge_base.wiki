# JdbcTemplate
## Описание JdbcTemplate
Этот класс представляет собой ядро поддержки JDBC в Spring.<br/>
Он способен выполнять все типы операторов SQL<br/>
Класс `JdbcTemplate` позволяет выдать базе данных оператор SQL люього типа, а также возвратить результат любого типа.<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 447_

## JdbcTemplate можно как создать в DAO, так и определить, как компонент Spring Bean
[Пример](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/jdbc_spring/jdbc_template_dao) с [тестом](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/test/java/ru/akhitev/kb/spring/jdbc_spring/jdbc_template_dao)
```java
public class FleetUnitDao implements InitializingBean {
    private static Logger logger = LoggerFactory.getLogger(FleetUnitDao.class);
    private JdbcTemplate jdbcTemplate;

    public FleetUnitDao(DataSource dataSource) {
        jdbcTemplate = new JdbcTemplate();
        jdbcTemplate.setDataSource(dataSource);
    }
    ...
}
```
```java
@Configuration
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

    @Bean
    public FleetUnitDao fleetUnitDao() {
        return new FleetUnitDao(dataSource());
    }
    ...
}
```
Как правило, `JdbcTemplate` инициализируется при создании DAO (в конструкторе или в setter'е). Сконфигурированный таким образом `JdbcTemplate` оказывается потокобезопасным.<br/>
Это означает, что `JdbcTemplate` также можно инициализировать как компонент Spring Bean и внедрить в нужные компоненты DAO
```java
public class ShipDao {
    private JdbcTemplate jdbcTemplate;

    public ShipDao(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }
    ...
}
```
```java
@Configuration
public class DbConfig {
    private static Logger logger = LoggerFactory.getLogger(DbConfig.class);

    @Bean
    public DataSource dataSource() {
        ...
    }
    ...
    @Bean
    public JdbcTemplate jdbcTemplate() {
        JdbcTemplate jdbcTemplate = new JdbcTemplate();
        jdbcTemplate.setDataSource(dataSource());
        return jdbcTemplate;
    }

    @Bean
    public ShipDao shipDao() {
        return new ShipDao(jdbcTemplate());
    }
}
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 448_

## queryForObject(...)
[Пример](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/jdbc_spring/jdbc_template_dao) с [тестом](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/test/java/ru/akhitev/kb/spring/jdbc_spring/jdbc_template_dao)
```java
public class FleetUnitDao implements InitializingBean {
    ...
    public String findNameById(Long id) {
        Object[] objects = new Object[]{id};
        return jdbcTemplate.queryForObject("select name from fleet_unit where id = ?",
                objects,
                String.class);
    }
    ...
}
```
В прведенном примере кодадля извлечений имени соединения флота используется метод `queryForObject()` из класса `JdbcTemplate`.<br/>
* Первый аргумент - запрос SQL
* Второй аргумент служит для привязки параметров запроса
* Третий - возвращаемый тип

_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 450_

[Назад к JDBC в Spring](JDBCinSpring)