Игра скобками при выводе конкатированной строки и значений
```java
int x = 0;
int y = 1;
int z = 2;
String s = "x, y, z = ";
System.out.println(s + x + y + z);
// > x, y, z = 012
```
Все переменные преобразуются к строке и результат идет на вход System.out.println(...)
```java
int x = 0;
int y = 1;
int z = 2;
String s = "x, y, z = ";
System.out.println(s + (x + y + z) );
// > x, y, z = 3
```
Вначале происходит сложение в скобках, а потом уже приведение к строке.