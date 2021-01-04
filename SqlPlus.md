# SQL*Plus
**SQL*Plus** - представляет собой _интерпретатор_ для SQL и PL/SQL, работающий в режиме командной строки.<br/>
К примеру, есть в комплекте с Oracle XE<BR/>
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.51_

## Запуск и логин в SQL*Plus
### Без передачи имени пользователя и пароля в аргументе
```cmd
PS C:\Users\Aleksei_Khitev> sqlplus

SQL*Plus: Release 18.0.0.0.0 - Production on Mon Jan 4 12:02:22 2021
Version 18.4.0.0.0

Copyright (c) 1982, 2018, Oracle.  All rights reserved.

Enter user-name: sys as SYSDBA
Enter password:

Connected to:
Oracle Database 18c Express Edition Release 18.0.0.0.0 - Production
Version 18.4.0.0.0

SQL> exit
Disconnected from Oracle Database 18c Express Edition Release 18.0.0.0.0 - Production
Version 18.4.0.0.0
```
### С передачей имени пользователя и пароля в аргументе
```cmd
PS C:\Users\Aleksei_Khitev> sqlplus sys/password as SYSDBA

SQL*Plus: Release 18.0.0.0.0 - Production on Mon Jan 4 12:05:37 2021
Version 18.4.0.0.0

Copyright (c) 1982, 2018, Oracle.  All rights reserved.


Connected to:
Oracle Database 18c Express Edition Release 18.0.0.0.0 - Production
Version 18.4.0.0.0

SQL>
```
### Запуск без подключения к БД
Это позволяет не оставлять логины и пароли в истории терминала и логиниться уже внутри SQL*Plus
```cmd
PS C:\Users\Aleksei_Khitev> sqlplus /nolog

SQL*Plus: Release 18.0.0.0.0 - Production on Mon Jan 4 12:07:42 2021
Version 18.4.0.0.0

Copyright (c) 1982, 2018, Oracle.  All rights reserved.

SQL> CONNECT sys/password as SYSDBA
Connected.
SQL>
```
### Подключение к сервису на нужном хосте
```cmd
sqlplus sys/password@//localhost/XEPDB1 as SYSDBA
```
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.53_<br/>
_https://docs.oracle.com/cd/B19306_01/server.102/b14357/qstart.htm_

## Выполнение SQL-инструкции
По умолчанию, конец инструкции - `;`
```sql
SQL> select * from Project;
        ID
----------
NAME
--------------------------------------------------------------------------------
         0
Main Project
SQL>
```
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.54_<br/>

## Выполнние команды PL/SQL в SQL*Plus
Ввод команды PL/SQL завершается символом косой черты `/`.<br/>
Косая черта должна находиться на отдельной строчке, не содержащей кикаких других команд.
```sql
SQL> BEGIN
  2  DBMS_OUTPUT.PUT_LINE('Тестовый вывод');
  3  END;
  4  /
```
Применяя команду `EXECUTE`, можно не вводить `BEGIN`, `END` и `/`
```sql
SQL> EXECUTE DBMS_OUTPUT.PUT_LINE('Тестовый вывод');
```
Команду ``EXECUTE` можно сократить до `EXEC`. Точка с запятой не обязательна.
```sql
SQL> EXEC DBMS_OUTPUT.PUT_LINE('Тестовый вывод')
```
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.55-56_<br/>

## Включение вывода DBMS сообщений
Включить сообщения можно выполнив команду `SET SERVEROUTPUT ON`
```sql
SQL> BEGIN
  2  DBMS_OUTPUT.PUT_LINE('Тестовый вывод');
  3  END;
  4  /

PL/SQL procedure successfully completed.

SQL> SET SERVEROUTPUT ON
SQL> BEGIN
  2  DBMS_OUTPUT.PUT_LINE('Тестовый вывод');
  3  END;
  4  /
Тестовый вывод

PL/SQL procedure successfully completed.

SQL>
```
_Фейерштейн С., Прибыл Б. Oracle PL/SQL. Для профессионалов. 6-е изд. Стр.55_<br/>

[Назад к TechSkills](TechSkills)