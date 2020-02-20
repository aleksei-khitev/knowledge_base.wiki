# Hibernate в Spring
## Hibernate и JPA
C версии 3.2 Hibernate в предоставляется реализация прикладного интерфейса JPA.<br/>
Это означает, что при разработке приложений с помощью библиотеки Hibernate в качестве поставщика услуг сохраняемости данных можно выбирать между собственным API библиотеки Hibernate и JPA API с поддержкой Hibernate<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 490_

## Класс сущности
В области ORM или JPA класс Java, объект которого преобразуется в структуру исходной реляционной БД, называется классом сущности (entity class)
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 490_

## Виды конфигурации Hibernate
При  определеии объекто-реляционных преобразований в Hibernate поддерживается два стля конфигурированя .<br/>
* Один предусматривает размещение информации о преобразовании в XML-файлах
* другой - применение аннотаций Java в классах сущностей.

_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 490_

## SessionFactory и ее конфигурация
Основной принцип действия Hibernate опирается на интерфейс `Session`, который получается из `SessionFactory`, реализующей фабрику сеансов Hibernate<br/>
[Пример](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/hibernate) с [ресурсами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/resources/spring/hibernate) и [тестами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/test/java/ru/akhitev/kb/spring/hibernate/dao)
```xml
<context:annotation-config />
<context:component-scan base-package="ru.akhitev.kb.spring.hibernate" />

<jdbc:embedded-database id="dataSource" type="H2">
    <jdbc:script location="spring/hibernate/schema.sql" />
    <jdbc:script location="spring/hibernate/data.sql" />
</jdbc:embedded-database>

<util:properties id="hibernateProperties">
    <prop key="hibernate.dialect">org.hibernate.dialect.H2Dialect</prop>
    <prop key="hibernate.max_fetch_depth">3</prop>
    <prop key="hibernate.jdbc.fetch_size">50</prop>
    <prop key="hibernate.jdbc.batch_size">10</prop>
    <prop key="hibernate.hbm2ddl.auto">update</prop>
    <prop key="hibernate.use_sql_comments">true</prop>
    <prop key="hibernate.show_sql">true</prop>
    <prop key="hibernate.format_sql">true</prop>
    <prop key="hibernate.use_sql_comments">true</prop>
</util:properties>

<bean id="sessionFactory"
      p:dataSource-ref="dataSource"
      p:packagesToScan="ru.akhitev.kb.spring.hibernate.entity"
      p:hibernateProperties-ref="hibernateProperties"
      class="org.springframework.orm.hibernate5.LocalSessionFactoryBean" />

<bean id="transactionManager"
      p:sessionFactory-ref="sessionFactory"
      class="org.springframework.orm.hibernate5.HibernateTransactionManager" />

<tx:annotation-driven />
```
`<context:component-scan`, чтобы увидеть компоненты, е аннотацией `@Repository`<br/>
`sessionFactory` является самой важной частью конфигурации, поскольку в нем определено немало свойств.<br/>
* Во-первых, необходимо внедрить компонент `dataSource`
* Во-Ворых, библиотеке Hibernate предписывается просмотреть объекты предметной области в пакете `ru.akhitev.kb.spring.hibernate.entity`
* В третьих, свойство `hibernateProperties` предотавляет подробности конфигурирования Hibernate

`transactionManager` требуется Hibernate для транзакционного доступа к данным в фабрике сеансов<br/>

Полный перечень свойств, поддерживаемых Hibernate доступен по [адресу](https://docs.jboss.org/hibernate/orm/5.2/userguide/html_single/Hibernate_User_Guide.html#configurations), в разделе 23<br/>
Некоторые свойства Hibernate:
| Свойство | Описание |
| ---- | ---- |
| `hibernate.dialect` |  Диалект БД для обработки запросов, которы должен использоваться в Hibernate.<br/>В Hibernate поддерживаются диалекты SQL для многих БД.<br/>Эти диалекты являются производными от `org.hibernate.dialect.Dialect`|
| `hibernate.max_fetch_depth` | Объявляет "глубину" для внешних соединений, когда одни преобразующие объекты связаны с другими преобразующими объектами.<br/>Позволяет предотвратить выборку средствами Hibernate слишком большого объема данных при наличии многих ложенных ассоциаций |
| `hibernate.jdbc.fetch_size` | бозначает количество записей из базового `ResultSet`, которы должен использоваться в Hibernate для извлечения записей из БД в каждой выборке.<br/>Допустим, что по запросу получен `ResultSet` из 500 записей.<br/>Если размер выборки равен 50, то для получения всех требующихся записей Hibernate придется произвести 10 выборок |
| `hibernate.jdbc.batch_size` | Указывает количество операций обновления, которые должны быть сгруппированы в пакет |
| `hibernate.show_sql` | Указывает, должна ли Hibernate направлять запросы SQL на консоль и в лог |
| `hibernate.format_sql` | Указывает, следует ли форматировать вывод записей SQL при выводе на консоль/лог |
| `hibernate.use_sql_comments` | Если `true`, то Hibernate сформирует комментарии в запросах SQL, чтобы упростить их отладку |

Аналогичный конфиг на Java
```java
@Configuration
@ComponentScan(basePackageClasses = Launcher.class)
@EnableTransactionManagement
public class AppConfig {
    private static Logger logger = LoggerFactory.getLogger(AppConfig.class);

    @Bean
    public DataSource dataSource() {
        try {
            return new EmbeddedDatabaseBuilder()
                    .addScripts("spring/hibernate/schema.sql, spring/hibernate/data.sql")
                    .build();
        } catch (Exception e) {
            logger.error("", e);
            return null;
        }
    }

    private Properties hibernateProperties() {
        Properties properties = new Properties();
        properties.put("hibernate.dialect", "org.hibernate.dialect.H2Dialect");
        properties.put("hibernate.use_sql_comments", true);
        properties.put("hibernate.show_sql", true);
        properties.put("hibernate.max_fetch_depth", 3);
        properties.put("hibernate.jdbc.batch_size", 10);
        properties.put("hibernate.jdbc.fetch_size", 50);
        return properties;
    }

    @Bean
    public SessionFactory sessionFactory() throws IOException {
        LocalSessionFactoryBean sessionFactoryBean = new LocalSessionFactoryBean();
        sessionFactoryBean.setDataSource(dataSource());
        sessionFactoryBean.setPackagesToScan("ru.akhitev.kb.spring.hibernate.entity");
        sessionFactoryBean.setHibernateProperties(hibernateProperties());
        sessionFactoryBean.afterPropertiesSet();
        return sessionFactoryBean.getObject();
    }

    @Bean
    public PlatformTransactionManager transactionManager() throws IOException {
        return new HibernateTransactionManager(sessionFactory());
    }
}
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 493, 497-498_

## Вывод параметров в лог
Для этого нужно в логгер добавить уровень логирования `org.hibernate.type` равный `debug` и `org.hibernate.type` равный `trace`<br/>
К примеру, в logback.xml
```xml
<logger name="org.hibernate.SQL" level="debug"/>
<logger name="org.hibernate.type" level="trace"/>
```

## Автогенерация таблиц БД
Hibernate можно передать свойство `hibernate.hbm2ddl.auto`, чтобы автоматически экспортировать схему DDL<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 499_

## Сущность
* Класс сущности снабжается аннотацией `@Entity`, где указывается на то, что это преобразуемый класс сущности.
* Аннотация `@Table` определяет имя таблицы в БД, в которую преобразуется эта сущность.
* Каждый преобразуемый атрибут снабжается аннотацией `@Column` с указанием имени столбца
* Аннотация `@Id`  указывает на то, что этот атрибут является первичным ключем объекта. В Hibernate он будет применяться, как однозначный идентификатор для управления экземплярами сущностей в пределах сеанса.
* Аннотация `@GeneratedValue` сообщает Hibernate, каким образом было сгенерировано значение идентификатора. `IDENTITY` означает, что идентфикатор сгенерированСУРБД во время вставки данных
* `@Temporal`. Преобразовывает дату и дает возможность получть в приложении доступ к свойству даты используя обычный `java.util.Date`. Нет в примере
* `@Version`. Hibernate сообщается, что в данном случае требуется применить механизм оптимистичной блокировки, а для его управлени - атрибут `version`. Всякий раз, когда Hibernate  обновляет запись, она сравнивает версию экземпляра сущности с версией в БД. Если версии совпадают, значит данные раньше не обновлялись и Hibernate обновит данные и увеличит значение в столбце `version` на 1. Но если версии отличаются, то это означает, что кто-то уже обновил запись, и тогда Hibernate сгенерировует `StaleObjectStateException`, которое Spring преобразует в `HibernateOptimisticLockingFailureException`

[Пример](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/java/ru/akhitev/kb/spring/hibernate) с [ресурсами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/main/resources/spring/hibernate) и [тестами](https://github.com/aleksei-khitev/knowledge_base/tree/master/spring/src/test/java/ru/akhitev/kb/spring/hibernate/dao)
```java
@Entity
@Table(name = "command_rank")
public class CommandRank {
    private Long id;
    private String name;
    private int version;

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id")
    public Long getId() {
        return id;
    }

    @Column(name = "name")
    public String getName() {
        return name;
    }

    @Version
    @Column(name = "version")
    public int getVersion() {
        return version;
    }

    //setters

    @Override
    public String toString() { return name + '(' + id + ')'; }
}
```
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 501_

## Опускание имен таблиц и колонок
Имена таблиц и столбцов могут быть опущены, если имена классов сущностей и атрибутов совпадают с именами таблиц и столбцов
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 501-502_

## Один ко многим
```java
@Entity
@Table(name = "command_rank")
public class CommandRank {
    ...
    @OneToMany(mappedBy = "commandRank",
            cascade = CascadeType.ALL,
            orphanRemoval = true,
            fetch = FetchType.EAGER)
    public List<FleetUnit> getFleetUnitsToCommand() {
        return fleetUnitsToCommand;
    }
    ...
}
```
Метод получения значения едици флота, которыми может командовать офицер в этом звании снабжен аннотацией `@OneToMany`, которая указыват на связь "один-ко-многим" с классом `FleetUnit`<br/>
В атрибуте `mappedBy` задается поле класса `FleetUnit`, обеспечивающее связь (по определению внешнего ключа таблицы `fk_command_rank` из `schema.sql`).<br/>
`cascade` означает, что операция обновления должна распространяться "каскадом" на порожденные записи.<br/>
`orphantRemoval` указывает, что после после обновления сведений о `FleetUnit`-ах записи, которые больше не существуют в набо, должны быть удалены из БД.
```java
@Entity
@Table(name = "fleet_unit")
public class FleetUnit {
    ...
    @ManyToOne
    @JoinColumn(name = "minimum_command_rank_id")
    public CommandRank getCommandRank() {
        return commandRank;
    }
    ...
}
```
В приведенном выше коде метод получения свйоства `commandRank` снабжен аннотацией `@ManyToOne`, где задается другая сторона связи с классом `CommandRank`<br/>
В этом коде былатакже указана аннотация `@JoinColumn` для столбца с именем внешнего ключа<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 504-505_

## Многие ко многим
Для преобразования связей "многие ко многим" требуется промежуточная таблица, через которую осуществляется соединение
```java
@Entity
@Table(name = "fleet_unit")
public class FleetUnit {
    ...
    @ManyToMany
    @JoinTable(name = "fleet_unit_ship",
            joinColumns = @JoinColumn(name = "fleet_unit_id"),
            inverseJoinColumns = @JoinColumn(name = "ship_id"))
    public List<Ship> getShips() {
        return ships;
    }
    ...
}
```
В приведенном выше коде метод получения кораблей снабжен аннотацией `@ManyToMany`.<br/>
`@JoinTable` указывает на промежуточную таблицу для соединения, которую долден искать Hibernate<br/>
В атрибуте `name` задается имя промежуточной таблицы, в атрибуте `joinColumns` определяется столбец с внешним ключем для `FleetUnit`, а в `inverseJoinColumns` - столбец с внешним ключем для `Ships`<br/>
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 506_

[Назад к Spring](Spring)