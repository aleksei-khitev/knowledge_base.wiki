# Java 8 Refactorings
## Аннонимные классы с одним методом в лямбды
### Много строчные лямбды в отдельные методы
* В лямбдах получится использовать `method reference`
* проще дебажить
* понятное название
https://www.youtube.com/watch?v=2xOtyGUTpQU&t=1405s

### Абстрактные классы с одни методом в функциональные интерфейсы
https://www.youtube.com/watch?v=2xOtyGUTpQU&t=1405s

### Цикл for each (в стиле java 6) в forEach
```java
for (SomeClass someclass : someCollection) {...}
```
в
```java
someCollection.forEach(...);
```
https://www.youtube.com/watch?v=2xOtyGUTpQU&t=1405s
