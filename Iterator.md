# Iterator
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
_Эккель Б. Философия Java. 4-е полное изд. Стр. 337_

## В итераторе remove() должен идти после next()
Итератор может удалить последний элемент, полученный при вызове `next()`<br/>
Это означает, что вызову `remove()` должен предшествовать вызов `next()`
```java
while(it.hasNext()) {
    it.next();
    it.remove();
}
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 338_

## Унификация с итератором
Принимая на входе метода итератор, можно унифицировать метод для работы с разными коллекциями
```java
public void someMethod(Iterator<SomeClass> it) {
    ...
}
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 338_

[Назад к Collections](Collections)