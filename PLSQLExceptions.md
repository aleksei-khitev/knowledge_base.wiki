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

[Назад к TechSkills](TechSkills)