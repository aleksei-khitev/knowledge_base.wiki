# Основы язык PL/SQL
## Структура блока PL/SQL
Как и в большинстве других процедурных языков,наименьшей единицей группировки кода является **блок**.<br/>
Он представляет соой фрагмент кода, определяющий границы выполнения и области видимости для объявлений переменных и обработки исключений.<br/>
PL/SQL позволяет создавать как _именованные_, так и _анонимный_ блоки, которые представляют собой пакеты, процедуры, функциии, триггеры или объектные типы.<br/>
Блок PL/SQL может содержать:

| Раздел | Описание | Обязателен? |
| --- | --- | --- |
| **Заголовок** | Используется только в именованных блоках и определяет способ вызова именованного блока или программы | Не обязателен |
| **Раздел объявлений** | Содержит описания переменных, курсоров и вложенных блоков, на которые имеются ссылки в исполняемом разделе и разделе исключений | Не обязателен |
| **Исполняемый раздел** | Команды, выполняемые ядром PL/SQL во время работы приложения | Обязателен |
| **Раздел исключений** | Обрабатывает исключения | Не обязателен |

![](https://github.com/aleksei-khitev/knowledge_base/blob/master/pl%20sql/fundamentals/block_structure.png)

Пример программы со всеми 4-мя блоками
![](https://github.com/aleksei-khitev/knowledge_base/blob/master/pl%20sql/fundamentals/procedure_with_all_blocks.png)

Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.75-76

## Анонимные блоки
Анонимные блоки вообще не содержат раздела заголовка. Блок начинается ключевым словом `DECLARE` или `BEGIN`<br/>
Анонимный блок не может быть вызван из другого блока, поскольку он не имеет идентификатора.<br/>
Поскольку анонимные блоки могут содержать собственные разделы объявлений и исключений, разработчики часто используют вложение анонимных блоков для:
* ограничений обасти видимости идентификаторов
* для организации обработки исключений в более крупных программах

Простейший анонимный блок
```sql
SYS@//localhost/XEPDB1 > BEGIN
  2      DBMS_OUTPUT.PUT_LINE(SYSDATE);
  3  END;
  4  /
14-JAN-21

PL/SQL procedure successfully completed.

SYS@//localhost/XEPDB1 >
```
Анонимный блок с добавлением раздела объявления
```sql
DECLARE
    l_current_date VARCHAR2(9);
BEGIN
    l_current_date := SYSDATE;
    DBMS_OUTPUT.PUT_LINE('Anon block with declaration. Sys date = ' || l_current_date);
END;
/
```
Анонимный блок с разделом исключений
```sql
DECLARE
    l_current_date VARCHAR2(9);
BEGIN
    l_current_date := SYSDATE;
    DBMS_OUTPUT.PUT_LINE('Anon block with declaration and exception. Sys date = ' || l_current_date);
EXCEPTION
    WHEN VALUE_ERROR
    THEN
        DBMS_OUTPUT.PUT_LINE('Проблемы с местом для стандартного вывода даты');
END;
/
```
Все 3 в [примере](https://github.com/aleksei-khitev/knowledge_base/blob/master/pl%20sql/fundamentals/anon_block.sql). Для запуска просто `SYS@//localhost/XEPDB1 > @anon_block`<br/>
Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.76-78

[Назад к TechSkills](TechSkills)