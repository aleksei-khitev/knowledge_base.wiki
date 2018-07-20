# Коллекции

## Generic в коллекциях и компиляция
Использование обобщенных типов предотвращает помещение неверного типа объекта в коллекцию на **стадии компиляции**<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 325_

## Сравнение Arrays.asList() и Collections.addAll()
`Arrays.asList(...)` принимает массив или список элементов, разделенных запятыми и преобразует их в объект `List`
```java
Collection<Integer> collection = new ArrayList<Integer>(Arrays.asList(1, 2, 3, 4));
Integer[] someArray = {9, 10, 11, 12};
List<integer> list = Arrays.asList(someArray);
```
`Collections.addAll(collection, ...)` получает объект `Collection` и массив (или список элементов, разделенных запятыми) и добавляет элементы в полученный объект `Collection`
```java
Collection<Integer> collection = ...;
Collections.addAll(collection, 11, 12, 13, 14);
Integer[] someArray = {9, 10, 8, 7};
Collections.addAll(collection, someArray);
```
* `Collections.addAll` работает **намного быстрее!**<br/>
* `Collections.addAll` работает с коллекцией, а `Arrays.asList` возвращает `List`
* `Arrays.asList` делает `List`, в основе которого массив, не поддерживающий **изменение размера**
* У `Arrays.asList` есть проблема каста, которой нет у `Collections.addAll`

Подробней о проблеме каста. У Arrays.asList может возникнуть такая проблема
```java
class Snow {}
class Powder extends Snow {}
class Light extends Powder {}
class Heavy extends Powder {}
class Crusty extends Snow {}
class Slush extends Snow {}
...
List<Snow> snow1 = Arrays.asList(new Crusty(), new Slush(), new Powder()); //Ok
List<Snow> snow2 = Arrays.asList(new Light(), new Heavy()); //Exception
// требуется List<Snow>, а полечено List<Powder>
```
Решить проблему можно через явное указание типа
```java
List<Snow> snow3 = Arrays.<Snow>asList(new Light(), new Heavy());
```
В Collections.addAll нет такой проблемы
```java
List<Snow> snow4 = new ArrayList<Snow>();
Collections.addAll(snow4, new Light(), new Heavy());
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 329-330_

## Явное указание типа у Arrays.asList
```java
Arrays.<SomeClass>asList
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 330_

## Печатное представление массива и коллекций
Для создания печатного представления массива, необходимо использовать `Arrays.toString()`<br/>
Коллекции выводят в печатном виде без посторонней помощи<br/>
Пример вывода `Collection` и `Map`
```
[кошка, собака, лиса]
[кошка=Киса, собака=Линда, лиса=Хитрюга]
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 330_

## Разница в скорости операций ArrayList и LinkedList
ArrayList
* превосходная скорость произвольного доступа к элементу
* относительная медленная операция удаления или вставки элемента в середине

LinkedList
* оптимальный последовательный доступ
* низкозатратная опреация вставки и удаления в середине
* произвольный доступ относительно медленный
_Эккель Б. Философия Java. 4-е полное изд. Стр. 333_

## Получение индекса объекта в List
Для этого используется метод `indexOf`, принимающий на вход объект<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 335_

## В List используется equals для сравнения
Только нужно учитывать, что в `List` сравнение идет по `equals`, так что объект должен быть эквивалентен тому, что в списке<br/>
Об этом нужно помнить в отношении, к примеру, таких методов, как `remove`, `removeAll`, `indexOf`<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 335_

## retainAll(subList)
Метод `retainAll` фактически выполняет операцию пересечения множеств, сохраняя все элементы списка, у котрого вызывается этот метод, которые присутствуют в списке, поданном ему на вход.
```java
copy.retainAll(sub);
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 335_

## removeAll(subList)
Метод `removeAll` удаляет в списке, на котором он вызван все элементы, входящие в список, поданный ему на вход<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 336_

## Вставка в середину списка
Метод `addAll` у `List` иммет перегруженную версию, позволяющую вставить элементы в середину списка<br/>
Первым аргументом идет индекса, с которого нужно вставить элементы
```java
someList.addAll(2, anotherList)
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 336_

## Получение итератора
Итератор можно запросить у `Collection` посредством метода `iterator()`<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 337_

## Методы итератора
У итератора есть методы `hasNext`, `next` и `remove`<br/>
Переборы итератора
```java
Iterator it = someClasses.iterator();
while(it.hasNext()) {
    SomeClass sc = it.next();
}
for (SomeClass sc : someclasses) { ... }
```

[Назад к Java 6](CoreJava)