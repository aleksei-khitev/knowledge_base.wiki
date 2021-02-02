# Циклы
## Простой цикл, EXIT, EXIT WHEN
```sql
LOOP
    исполняемые_команды
END LOOP;
```
Этот цикл будет бесконечным<br/>
Цикл завершается, если в теле цикла выполняется команда `EXIT` или `EXIT WHEN условие`
```sql
LOOP
    ...
    IF balance_remaining < 1000
    THEN
        EXIT;
    ELSE
        apply_something(balance_remaining);
    END IF;
END LOOP;
```
При помощи `EXIT WHEN`, можно написать компактнее
```sql
LOOP
    ...
    EXIT WHEN balance_remaining < 1000;
    apply_something(balance_remaining);
END LOOP;
```
В PL/SQL нет цикла **REPEAT UNTIL**, так что .это поведение можно сымитировать с помощью `EXIT WHEN условие;`<br/>
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.116-118_

[Назад к TechSkills](TechSkills)