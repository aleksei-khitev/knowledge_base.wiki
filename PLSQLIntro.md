# PL/SQL Introduction
**PL/SQL** - это сокращение от **P**rocedural **L**anguage extensions to the **S**tructured **Q**uery **L**anguage.<br/>
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.36_

## Определяющие характеристики PL/SQL
* Высокая структурированность, удобочитаемость и доступность
* Стандартный переносимый язык разработки приложений для баз данныз Oracle
* Встроенный язык
* Высокопроизводительный, высокоинтегрированный язык БД

_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.36_

## Пример интеграции PL/SQL и SQL в Oracle
```sql
DECLARE
    l_book_count INTEGER;
BEGIN
    SELECT COUNT(*)
    INTO l_book_count
    FROM books
    WHERE author LIKE '%FEUERSTEIN, STEVEN%';

    DBMS_OUTPUT.PUT_LINE(
        'Стивен является автором (или соавтором) ' ||
        l_book_count ||
        ' книг.');

    -- Я решил изменить написаие своего имени ...
    UPDATE books
    SET author = REPLACE (author, 'STEVEN', 'STEPHEN')
    WHERE author LIKE '%FEUERSTEIN, STEVEN%';
END;
```
`DBMS_OUTPUT.PUT_LINE` встроенная в пакет `DBMS_OUTPUT`, входящий в состав Oracle процедура вывода.<br/>
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.39-40_

[Назад к TechSkills](TechSkills)