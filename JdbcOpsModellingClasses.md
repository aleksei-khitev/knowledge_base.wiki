# Классы, моделирующие операции в JDBC (MappingSqlQuery, SqlUpdate...)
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
[Пример](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/jdbc_spring/jdbc_template_dao_repostiroy) с [тестами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/test/java/ru/akhitev/kb/spring/jdbc_spring/jdbc_template_dao_repostiroy/dao)
```java
public class SelectAllFleetUnits extends MappingSqlQuery<FleetUnit> {
    private static final String QUERY = "select * from fleet_unit";

    public SelectAllFleetUnits(DataSource dataSource) {
        super(dataSource, QUERY);
    }

    @Override
    protected FleetUnit mapRow(ResultSet rs, int rowNum) throws SQLException {
        FleetUnit fleetUnit = new FleetUnit();
        fleetUnit.setId(rs.getLong("id"));
        fleetUnit.setName(rs.getString("name"));
        return fleetUnit;
    }
}
```
```java
@Repository
public class FleetUnitDao implements InitializingBean {
    ...
    private SelectAllFleetUnits selectAllFleetUnits;

    @Autowired
    public FleetUnitDao(DataSource dataSource) {
        ...
        selectAllFleetUnits = new SelectAllFleetUnits(dataSource);
    }

    public List<FleetUnit> findAll() {
        return selectAllFleetUnits.execute();
    }
    ...
}
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 462-463_

## MappingSqlQuery с параметром
[Пример](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/jdbc_spring/jdbc_template_dao_repostiroy) с [тестами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/test/java/ru/akhitev/kb/spring/jdbc_spring/jdbc_template_dao_repostiroy/dao)
```java
public class SelectFleetUnitNameById extends MappingSqlQuery<String> {
    private static final String QUERY = "select name from fleet_unit where id = :id";

    public SelectFleetUnitNameById(DataSource dataSource) {
        super(dataSource, QUERY);
        super.declareParameter(new SqlParameter("id", Types.INTEGER));
    }

    @Override
    protected String mapRow(ResultSet rs, int rowNum) throws SQLException {
        return rs.getString("name");
    }
}
```
В конструторе вызывается `super.declareParameter(new SqlParameter("id", Types.INTEGER));`, что позволяет потом передать параметр.
```java
@Repository
public class FleetUnitDao implements InitializingBean {
    ...
    private SelectFleetUnitNameById selectFleetUnitNameById;

    @Autowired
    public FleetUnitDao(DataSource dataSource) {
        jdbcTemplate = new JdbcTemplate();
        jdbcTemplate.setDataSource(dataSource);
        selectAllFleetUnits = new SelectAllFleetUnits(dataSource);
        selectFleetUnitNameById = new SelectFleetUnitNameById(dataSource);
    }
    ...
    public String findNameById(Long id) {
        Map<String, Object> parameters = new HashMap<>();
        parameters.put("id", id);
        List<String> names = selectFleetUnitNameById.executeByNamedParam(parameters);
        if (names.size() > 0) {
            return names.get(0);
        } else {
            return null;
        }
    }
    ...
}
```
Чтобы передать параметры, выполняется не `execute()`, а `executeByNamedParam(parameters)`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 465-466_

## Слабость MappingSqlQuery
Важно отметить, что `MappingSqlQuery<T>` подходит только для преобразования одной строки таблицы БД в объект предметной области.<br/>
Для вложенного объекта по-прежнему приходится применять `JdbcTemplate` вместе с `ResultSetExtractor`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 467_

## SqlUpdate

_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 468_

[Назад к JDBC в Spring](JDBCinSpring)