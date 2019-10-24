# java.time
## LocalDate
Можно создать через `LocalDate.now()`, через `LocalDate.of()`<br/>
После создания, легко получить интересные данные, как количство дней в месяце/годе, год/день/месяц, день недели. день года, високосный ли это год и прочее.<br/>
Кроме того, можно использовать метод `int get(TemporalField field)`
```java
private static void playWithLocalDate() {
    LocalDate localDate = LocalDate.of(2019, 10, 20);
    System.out.println("localDate.getYear() " + localDate.getYear());
    System.out.println("localDate.getMonth() " + localDate.getMonth());
    System.out.println("localDate.getDayOfMonth() " + localDate.getDayOfMonth());
    System.out.println("localDate.getDayOfWeek() " + localDate.getDayOfWeek());
    System.out.println("localDate.getDayOfYear() " + localDate.getDayOfYear());
    System.out.println("localDate.lengthOfMonth() " + localDate.lengthOfMonth());
    System.out.println("localDate.lengthOfYear() " + localDate.lengthOfYear());
    System.out.println("localDate.isLeapYear() " + localDate.isLeapYear());
    localDate = LocalDate.now();
    System.out.println("Now " + localDate);
    int year = localDate.get(ChronoField.YEAR);
    int month = localDate.get(ChronoField.MONTH_OF_YEAR);
    int day = localDate.get(ChronoField.DAY_OF_MONTH);
    System.out.println(year + " " + month + " " + day);
}
```
Вывод
```
localDate.getYear() 2019
localDate.getMonth() OCTOBER
localDate.getDayOfMonth() 20
localDate.getDayOfWeek() SUNDAY
localDate.getDayOfYear() 293
localDate.lengthOfMonth() 31
localDate.lengthOfYear() 365
localDate.isLeapYear() false
Now 2019-10-24
2019 10 24
```
_Urma R.G,.... Java 8 in Action: Lambdas, streams, and functional-style programming. Page 345_

## LocalTime

_Urma R.G,.... Java 8 in Action: Lambdas, streams, and functional-style programming. Page 345-346_

[Назад к Java 8](CoreJava)