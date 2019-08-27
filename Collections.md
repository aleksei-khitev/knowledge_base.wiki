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

[Назад к Массивам и Коллеккиям](ArraysAndCollections)