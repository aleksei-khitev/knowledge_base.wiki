# Внутренние классы
## Доступность внешнего класса внутреннему
Внутренний класс автоматически имеет доступ к членам внешнего класса.<br/>
Внутренний класс должен иметь ссылку на определенный объект окружающего класса, ответственного за его создание. При обращении к члену окружающего класса эта ссылка используется для вызова нужного члена. Объект внутреннего класса можно создать только в сочетании с объектом внешнего класса.
```java
public class Sequence {
    private Object[] items;
    ...

    private class SequenceSelector {
        private int i = 0;
        public Object current() {
            return items[i];
        }
        ...
    }

    public SequenceSelector selector() {
        return new SequenceSelector();
    }

    public static void main(String[] args) {
        Sequence sequence = new Sequence();
        ...
        SequenceSelector selector = sequence.selector();
        ...
        System.out.println(selector.current());
        ...
    }
}
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 291_

[Назад (Core Java)](CoreJava)