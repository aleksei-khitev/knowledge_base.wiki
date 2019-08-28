# Коллекции

* [Iterator](Iterator)
* [List](ArrayListLinkedList)
* [Set](Set)
* [Stack/Queue](StackQueue)
* [Map](Map)

## Пример обратного компаратора
`Collections.reverseOrder()`  возвращает обратный компаратор<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 352_

## Проверка наличия ключа или значения в Map
`containsKey` и `containsValue` проверяют наличие ключа или значения в Map<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 347_

## Получение Set ключей из Map
Метод `keySet`возвращает `Set` ключей `Map`<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 349_

## AbstractCollection
Абстрактный класс `AbstractCollection` позволяет создать новый подтип коллекции без избыточного дублирования кода.<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 353_

## Интерфейс Iterable
Интерфейс `Iterable` содержит метод `iterator()`, который должен возвращать `Iterator`<br/>
Этот интерфейс позволяет использовать конструкцию
```java
for (SomeClass someObject : someCollection) {
...
}
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 356_

## Заполнение Collection ссылками на один объект через Collections.nCopies(...)
Мтоде `Collections.nCopies(...)` возвращает `List`, заполненный один и тем же экземпляром объекта, переденным в метод.
```java
public class ByNCopies {
    public static void main(String[] args) {
        List<SomeSubClass> list = new ArrayList<>(Collections.nCopies(5, new SomeSubClass()));
        System.out.println(list);
    }

    private static class SomeSubClass {}
}
```
Вывод:
```
[ru.akhitev.kb.java6.collections.filling.ByNCopies$SomeSubClass@6d06d69c, ru.akhitev.kb.java6.collections.filling.ByNCopies$SomeSubClass@6d06d69c, ru.akhitev.kb.java6.collections.filling.ByNCopies$SomeSubClass@6d06d69c, ru.akhitev.kb.java6.collections.filling.ByNCopies$SomeSubClass@6d06d69c, ru.akhitev.kb.java6.collections.filling.ByNCopies$SomeSubClass@6d06d69c]
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 638_

## Заполнение Collection ссылками на один объект через Collections.fill(...)
Метод `Collections.fill(...)` тоже заполняет `List` одним и тем же экземпляром, но при этом он может только *заменять* элементы списка, уже существующие в нем. Он не может добавлять новые элементы.
```java
public class ByFill {
    public static void main(String[] args) {
        List<SomeSubClass> list = new ArrayList<>();
        list.add(new SomeSubClass());
        list.add(new SomeSubClass());
        list.add(new SomeSubClass());
        System.out.println(list);
        Collections.fill(list, new SomeSubClass());
        System.out.println(list);
    }

    private static class SomeSubClass {}
}
```
Вывод:
```
[ru.akhitev.kb.java6.collections.filling.ByFill$SomeSubClass@6d06d69c, ru.akhitev.kb.java6.collections.filling.ByFill$SomeSubClass@7852e922, ru.akhitev.kb.java6.collections.filling.ByFill$SomeSubClass@4e25154f]
[ru.akhitev.kb.java6.collections.filling.ByFill$SomeSubClass@70dea4e, ru.akhitev.kb.java6.collections.filling.ByFill$SomeSubClass@70dea4e, ru.akhitev.kb.java6.collections.filling.ByFill$SomeSubClass@70dea4e]
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 638_

## Необязательные операции
Реализации `Collection` не обязаны предоставлять работоспособные реализации некоторых методов интерфейса `Collection`. Такие методы в интерфейсе называются *необязательными операциями* (*Optional operation*)<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 653_

## Неподдерживаемые операции
В случае, если операция не поддерживается, будет выброшено исключение `UnsupportedMOperationException`<br/>
Самый частая причина такого исключения - коллекции на основе структуры данных с фиксированным размером (`List` сформированный через `Arrays.asList`)<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 654_

## Collections.unmodifiable[List, Set, Map, Collection и другие ]
Возвращают коллекцию, которая не может изменяться
```java
public class UnmodifiableCollection {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("a");
        list.add("b");
        list.add("c");
        List<String> unmodifiableList = Collections.unmodifiableList(list);
        unmodifiableList.add("d");
    }
}
```
Вывод
```
Exception in thread "main" java.lang.UnsupportedOperationException
	at java.util.Collections$UnmodifiableCollection.add(Collections.java:1055)
	at ru.akhitev.kb.java6.collections.UnmodifiableCollection.main(UnmodifiableCollection.java:14)
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 655-656_

## Методы Collection
| Метод | Возвращаемы тип | Краткое описание | Обязательный или нет |
| ------------- | ------------- | ------------- |------------- |
| `add(T)` | `boolean` | Возвращает `false`, если элемет не был добавлен | Нет |
| `addAll(Collection<? extends T>)` | `boolean` | Возвращает `false`, если элемет не был добавлен | Нет |
| `clear()` | `void` | | Нет |
| `contains(T)` | `boolean` | | Да |
| `containsAll(Colleaction<?>)` | `boolean` | Возвращает `true`, если содержатся все элементы | Да |
| `isEmpty()` | `boolean` | | Да |
| `iterator()` | `Iterator<T>` | | Да |
| `remove(Object)` | `boolean` |  Если аргумент содержится в коллекции, то *один* его экземпляр удаляется.<br/>Возвращает `true` при успешном удалении | Нет |
| `removeAll(Collection<?>)` | `boolean` | Удаляет все элементы, содержащиес в аргументе.<br/>Если было хотя бы одно удаление вернет `true` | Нет |
| `retainAll<Collection<?>)` | `boolean` | Оставляет в коллекции только те элменты, которые были в аргументе<br/>Возвращает `true`, если произошли какие либо изменения | Нет |
| `size()` | int | | Да |
| `toArray()` | `Obect[]` | | Да |
| `toArray(T[] a)` | `T[]` | Возвращает массив, содержащий все элементы коллекции, тип которых совпадает с типом массива аргумента (вместо `Object`) | Да |

_Эккель Б. Философия Java. 4-е полное изд. Стр. 650-651_

[Назад к Массивам и Коллеккиям](ArraysAndCollections)