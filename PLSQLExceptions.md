# Исключения
## Объявление именованных исключений
В блоке объявлений переменных можно сделать свое исключение<br/>
При помощи оператора `RAISE` можно его бросить<br/>
И в разделе `EXCEPTION` можно поймать исключение и определить нужные действия в ветках `WHEN`
```sql
CREATE OR REPLACE PROCEDURE throw_and_catch_exception
IS
    l_some_custom_exception EXCEPTION;
BEGIN
    IF 0 = 0
    THEN
        RAISE l_some_custom_exception;
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND
    THEN
        DBMS_OUTPUT.PUT_LINE('not found exception');
        RAISE;
    WHEN l_some_custom_exception
    THEN
        DBMS_OUTPUT.PUT_LINE('custom exception');
        RAISE;
END;

```
[Пример](https://github.com/aleksei-khitev/knowledge_base/blob/master/pl%20sql/introduction/throw_and_catch_exception_example.sql)<br/>
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.134-135_

## Обработка ошибки по коду
Большниство ошибок имеют лишь код и пояснение, а не определенное исключение.<br/>
Стандартные исключения можно посмотреть на страницах 138-139 книжки Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд.<br/>
Для обработки по коду ошибки, нужно
```sql
EXCEPTION
    WHEN OTHERS THEN
        IF SQLCODE = -1843 THEN
...
```
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.135_

## Связывание имени исключения с кодом ошибки через EXCEPTION_INIT
Директива компилятора `EXCEPTION_INIT` связывает идентификатор, объявленный с ключевым словом `EXCEPTION` с внутренним кодом ошибки.
```sql
PROCEDURE my_procedure
IS
    invalid_month EXCEPTION;
    PRAGMA EXCEPTION_INIT (invalid_month, -1843);
BEGIN
    ...
EXCEPTION
    WHEN invalid_month THEN
...
```
Номером ошибки может служить любое число со следующими ограничениями:
* Номер не может быть равен `-1403`
* Номер ошибки не может равен `0` или любому _положительному числу_, кроме `100`
* Номер ошибки не может быть отрицательным числом меньшим `-1 000 000`

_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.136_

## Инициация исключения командой RAISE
Команда `RAISE` позволяет бросить инициировать именованное исключение (свои или системные, объявленные в пакете `STANDARD`)<br/>
* `RAISE имя_исключения;`
* `RAISE имя_пакета.имя_исключения;`
* `RAISE;`

_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.140-141_

## RAISE_APPLICATION_ERROR
`RAISE_APPLICATION_ERROR` предназначен для инициирования исключений, специфичеких для приложения.<br/>
В отличии от `RAISE` позволяет связать с исключением сообщение об ошибке
```sql
RAISE_APPLICATION_ERROR(code, message);
```
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.141-142_

## Обработка исключений
```sql
...
BEGIN 
    ... команды ...
[ EXCEPTION
    ... Обработка ...
END;
```
Внутри блока `EXCEPTION` выбор исключений для различной обработки происходит в блоке `WHEN`
```sql
WHEN имя_исключения [OR другое_исключение ... ]
THEN
    команды
[ WHEN OTHERS
THEN
    команды ]
```
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.142-143_

[Назад к TechSkills](TechSkills)