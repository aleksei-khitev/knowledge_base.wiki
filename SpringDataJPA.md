# Spring Data JPA
## О Spring Data JPA
Spring Data JPA является подпроектом, разработанным в рамках проекта Spring Data.<br/>
Главное предназначение проекта Spring Data JPA - предоставить дополнительные возможности для упрощения разработки приложений с помощью JPA.
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 578_

## Repository и CrudRepository
Одним из главных понятий в Spring Data JPA и всех его подпроектах является абстракция информационного хранилища типа `@Repostiroy`, относящаяся к проекту Spring Data Commons.<br/>
В Spring Data JPA абстракция информационного хранилища служит оболочкой, в которую заключается `EntityManager` и предоставляется простой интерфейс для доступа к данным через JPA.<br/>
Главным в Spring Data JPA является маркерный интерфейс `org.springframework.data.repository.Repository<T, ID>`, входящий в Spring Data Commons.<br/>
В Spring Data предоставляются различные расширения `Repository`, один из которых является `org.springframework.data.repository.CrudRepository<T, ID>`
```java
@NoRepositoryBean
public interface CrudRepository<T, ID> extends Repository<T, ID> {
	<S extends T> S save(S entity);
	<S extends T> Iterable<S> saveAll(Iterable<S> entities);
	Optional<T> findById(ID id);
	boolean existsById(ID id);
	Iterable<T> findAll();
	Iterable<T> findAllById(Iterable<ID> ids);
	long count();
	void deleteById(ID id);
	void delete(T entity);
	void deleteAll(Iterable<? extends T> entities);
	void deleteAll();
}
```
Чтобы воспользоваться репозиторием, необходимо определить его в конфигурации Spring.
_Козмина Ю., Харроп Р., Шефер К., Хо К., Spring 5 для профессионалов. Стр. 579-581_

[Назад к JPA 2 в Spring](JPA2InSpring)