# Коллекции

* [List](ArrayListLinkedList)
* [Iterator](Iterator)
* [Stack/Queue](StackQueue)
* [Set](Set)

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

[Назад к Массивам и Коллеккиям](ArraysAndCollections)