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

## Аккуратность при queryForObject() у JdbcTemplate
В `JdbcTemplate` в методе `queryForObject(...)` использовался обычный заполнитель (знак `?`), а значение этого параметра пришлось передавать в виде массива типа `Object`.<br/>
Если применять обычный заполнитель, то очень важен порядок указания параметров.<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 450_

## NamedParameterJdbcTemplate
В качестве альтернативы, можно использовать именнованные параметры запроса, чтобы гарантировать точную привязку параметров. В Spring это обеспечивает `NamedParameterJdbcTemplate` (из `org.springframework.jdbc.core.namedparam`)<br/>
Причем, `DataSource` у него передается в конструкторе.
[Пример](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/jdbc_spring/jdbc_template_dao) с [тестом](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/test/java/ru/akhitev/kb/spring/jdbc_spring/jdbc_template_dao)
```java
@Bean
public NamedParameterJdbcTemplate jdbcTemplate() {
    return new NamedParameterJdbcTemplate(dataSource());
}
```
```java
public class ShipDao {
    private NamedParameterJdbcTemplate namedParameterJdbcTemplate;

    public ShipDao(NamedParameterJdbcTemplate namedParameterJdbcTemplate) {
        this.namedParameterJdbcTemplate = namedParameterJdbcTemplate;
    }

    public String findNameById(Long id) {
        Map<String, Object> parameters = new HashMap<>();
        parameters.put("id", id);
        return namedParameterJdbcTemplate.queryForObject("select name from ship where id = :id",
                parameters,
                String.class);
    }
}
```
Вместо заполнителя `?` в данном случае применяется именованный параметр, предваряемый двоеточием, а параметры передаются, как `Map`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 450-451_

## RowMapper
Вместо извлечения одиночного значения обычно требуется запрашивать одну или несколько строк из таблицы базы данных, а затем преобразовывать кажду строку в соотвестсвующий объект предметной области.<br/>
В Spring предоставляется интерфейс `RowMapper<T>`, предоставляющий простой способ преобразования `ResultSet`, полученного через JDBC в объекты POJO.<br/>
[Пример](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/jdbc_spring/jdbc_template_dao) с [тестом](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/test/java/ru/akhitev/kb/spring/jdbc_spring/jdbc_template_dao)
```java
public class ShipDao {
    ...
    public List<Ship> findAll() {
        return namedParameterJdbcTemplate.query("select * from ship", new ShipRowMapper());
    }
    ...
    private static final class ShipRowMapper implements RowMapper<Ship> {

        @Override
        public Ship mapRow(ResultSet rs, int rowNum) throws SQLException {
            Ship ship = new Ship();
            ship.setId(rs.getLong("id"));
            ship.setFleetUnitId(rs.getLong("fleet_unit_id"));
            ship.setName(rs.getString("name"));
            ship.setType(rs.getString("type"));
            ship.setShipClass(rs.getString("ship_class"));
            return ship;
        }
    }
}
```
Если воспользоваться лямбда-выражениями из Java 8, то можно переделать передачу `RowMapper`
```java
public class FleetUnitDao implements InitializingBean {
    ...
    public List<FleetUnit> findAll() {
        return jdbcTemplate.query("select * from fleet_unit", (ResultSet rs, int rowNum) -> {
            FleetUnit fleetUnit = new FleetUnit();
            fleetUnit.setId(rs.getLong("id"));
            fleetUnit.setName(rs.getString("name"));
            return fleetUnit;
        });
    }
    ...
}
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 452_

## Ограничение RowMapper
Интерфейс `RowMapper<T>` пригоден только для преобразования строки из таблицы БД в объект предметной области.<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 455_

## ResultSetExtractor
Если посмотреть на более сложный случай, в котором требуется извлечь данные из родительской и дочерней таблиц БД с помощью операции соединения, а затем преобразовать данные в список POJO.<br/>
Интерфейс `RowMapper<T>` пригоден только для преобразования строки из таблицы БД в объект предметной области.<br/>
Для более сложной структуры объектов следует применять интерфейс `ResultSetExtractor`<br/>
[Пример](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/jdbc_spring/jdbc_template_dao) с [тестом](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/test/java/ru/akhitev/kb/spring/jdbc_spring/jdbc_template_dao)
```java
public class FleetUnitDao implements InitializingBean {
    ...
    public List<FleetUnit> findAllWithShips() {
        return jdbcTemplate.query("select f.id as f_id, f.name as fleet_unit_name, " +
                "s.id as ship_id, s.name as ship_name, s.fleet_unit_id, s.type, s.ship_class " +
                "from fleet_unit f " +
                "left join ship s on f.id = s.fleet_unit_id", new FLeetUnitResultSetExtractor());
    }
    ...
    public static final class FLeetUnitResultSetExtractor implements ResultSetExtractor<List<FleetUnit>> {

        @Override
        public List<FleetUnit> extractData(ResultSet rs) throws SQLException, DataAccessException {
            Map<Long, FleetUnit> map = new HashMap<>();
            FleetUnit fleetUnit = null;
            while (rs.next()) {
                Long id = rs.getLong("f_id");
                fleetUnit = map.get(id);
                if (fleetUnit == null) {
                    fleetUnit = new FleetUnit();
                    fleetUnit.setId(id);
                    fleetUnit.setName(rs.getString("fleet_unit_name"));
                    fleetUnit.setShips(new ArrayList<>());
                    map.put(id, fleetUnit);
                }
                long shipId = rs.getLong("ship_id");
                if (shipId > 0) {
                    Ship ship = new Ship();
                    ship.setId(shipId);
                    ship.setName(rs.getString("ship_name"));
                    ship.setFleetUnitId(id);
                    ship.setType(rs.getString("type"));
                    ship.setShipClass(rs.getString("ship_class"));
                    fleetUnit.addShip(ship);
                }
            }
            return new ArrayList<>(map.values());
        }
    }
}
```
Можно, опять же, заменть на лямбду.<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 455_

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

[Назад к JDBC в Spring](JDBCinSpring)