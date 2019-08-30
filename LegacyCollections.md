# Legacy Коллекции
## Vector
`Vector` - аналог `ArrayList`, но только с длинными и неуклюжими именами методов.<br/>
В Java 2 его переработали и теперь с ним можно обращаться, как с коллекцией (он расширяет `AbstractList`, который расширяет `AbstractCollection`, который реализует `Collection`).<br/>
Но не стоит относится к нему отпимистично.Находится в Javaтольо для поддержки старого кода.<br/>
```java
        Vector<String> vector = new Vector<>();
        vector.addElement("a");
        vector.add("b");
        vector.setElementAt("aaa", 0);
        System.out.println(vector.elementAt(1));
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 716_

## Enumiration
Интерфейс, предшественник итератора. Имеет только 2 метода `hasMoreElements()` и `nextElement()`<br/>
У `Vector` получается через вызов метода `elements()`<br/>
Для любой коллекции можно получить `Enumiration` через вызов `Collections.enumiration(...)`
```java
        Vector<String> vector = new Vector<>();
       // Наполнение чем то
        Enumeration<String> enumeration = vector.elements();
        while(enumeration.hasMoreElements()) {
            System.out.println(enumeration.nextElement());
        }
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 717_

[Назад к Collections](Collections)