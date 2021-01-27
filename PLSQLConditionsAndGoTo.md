# Условия и переходы в PL/SQL
## IF-THEN
```sql
IF условие
THEN
    юююдействия
END IF;
```
_условие_ - логическая переменна, константа или логичечкое выражение с результатом `TRUE`, `FALSE` или `NULL`<br/>
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.98_

## Трехзначная логика в IF
Значение может быть и `NULL` и в этом случае, будут выполнены операции из `ELSE` (по трехзначной логике)
```sql
CREATE OR REPLACE PROCEDURE three_values_logic (flag IN BOOLEAN)
IS
BEGIN
    IF flag
    THEN
        DBMS_OUTPUT.PUT_LINE('Then branch. Condition = ' || diutil.bool_to_int(flag));
    ELSE
        DBMS_OUTPUT.PUT_LINE('Else branch. Condition = ' || diutil.bool_to_int(flag));
    END IF;
END;
/

execute three_values_logic(TRUE);
execute three_values_logic(FALSE);
execute three_values_logic(NULL);
```
[Пример](https://github.com/aleksei-khitev/knowledge_base/blob/master/pl%20sql/conditions/three_vals_if.sql)
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.99_

## Проверка значения на NULL
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.99_

[Назад к TechSkills](TechSkills)