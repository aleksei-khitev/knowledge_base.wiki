# PL/SQL Introduction
**PL/SQL** - это сокращение от **P**rocedural **L**anguage extensions to the **S**tructured **Q**uery **L**anguage.<br/>
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.36_

## Определяющие характеристики PL/SQL
* Высокая структурированность, удобочитаемость и доступность
* Стандартный переносимый язык разработки приложений для баз данныз Oracle
* Встроенный язык
* Высокопроизводительный, высокоинтегрированный язык БД

_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.36_

## Просмотр Dbms output
В SQL Developer, открываем `View` -> `Dbms Output` -> Жмем на "плюсик" и подключаемся к нужному рабочему пространству

## Пример интеграции PL/SQL и SQL в Oracle
```sql
DECLARE
    l_notes_count INTEGER;
BEGIN
    SELECT COUNT(*)
    INTO l_notes_count
    FROM Note
    WHERE project_id = 0;

    DBMS_OUTPUT.PUT_LINE(
        'У проекта  ' ||
        l_notes_count ||
        ' заметок');

    -- После миграции вики на другую платформу, обновим ссылки 
    UPDATE Reference_Link
    SET link = REPLACE (link, 'confluence', 'mediawiki')
    WHERE link LIKE '%confluence%';
END;
```
Вывод в _Dbms Output_
```
У проекта  3 заметок
```
Проверяем в sql
```sql
select * from Reference_Link
```
```
0	0	wiki	http://www.mediawiki.com/VeryImportantProject
1	0	jira	http://www.jira.com/VIProj
```
`DBMS_OUTPUT.PUT_LINE` встроенная в пакет `DBMS_OUTPUT`, входящий в состав Oracle процедура вывода.<br/>
[Код](https://github.com/aleksei-khitev/knowledge_base/blob/master/pl%20sql/introduction/pl_sql_and_sql_integration.sql)<br/>
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.39-40_

## Управляющие конструкции и логические условия
PL/SQL содержит набор команд для управления последовательностью выполнения, включая:
* `IF` и `CASE`
* `FOR`, `WHILE` и `LOOP`
* `GOTO`
* Прочие

С помощью `CREATE OR REPLACE PROCEDURE` можно скомпилировать процедуру, а при помощи `EXECUTE имя()` - можно ее вызвать
```sql
CREATE OR REPLACE PROCEDURE anything_critical (project_id IN Project.id%TYPE)
IS
    l_story_points_remaining NUMBER;
BEGIN
    l_story_points_remaining := 10;
    DBMS_OUTPUT.PUT_LINE('Запланированно ' || l_story_points_remaining || ' SP');

    UPDATE Task
    SET status_id = 0
    WHERE status_id < 2;
    DBMS_OUTPUT.PUT_LINE('Все задачи IN PROGRESS переведены в OPENED');

    FOR task IN (
        SELECT * FROM Task
        WHERE status_id < 2
        ORDER BY priority_id
    )  LOOP
        DBMS_OUTPUT.PUT_LINE('Текущий запас SP ' || l_story_points_remaining);
        IF l_story_points_remaining - task.estimation > 0
        THEN
            UPDATE Task t
            SET t.status_id = 1
            WHERE id = task.id;
            DBMS_OUTPUT.PUT_LINE('Задача с ID ' || task.id || ' переведена в IN PROGRESS');

            l_story_points_remaining := l_story_points_remaining - task.estimation;
        ELSE
            DBMS_OUTPUT.PUT_LINE('Осталось мало SP (' || l_story_points_remaining || ') - завершаемся');
            EXIT;
        END IF;
    END LOOP;
END anything_critical;
```
Для запуска
```
EXECUTE anything_critical(0);
```
[Пример](https://github.com/aleksei-khitev/knowledge_base/blob/master/pl%20sql/introduction/control_structures_example.sql)<br/>
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.40-41_

[Назад к TechSkills](TechSkills)