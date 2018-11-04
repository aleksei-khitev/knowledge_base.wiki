# Java 8 Refactorings
## Аннонимные классы с одним методом в лямбды
### Много строчные лямбды в отдельные методы
* В лямбдах получится использовать `method reference`
* проще дебажить
* понятное название

### Абстрактные классы с одни методом в функциональные интерфейсы

### Цикл for each (в стиле java 6) в forEach
```java
for (SomeClass someclass : someCollection) {...}
```
в
```java
someCollection.forEach(...);
```

