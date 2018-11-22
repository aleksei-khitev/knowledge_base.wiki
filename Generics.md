# Обобщенные типы
## Простой пример generic'а
```java
public class Ship<T> {
    private T banner;
    public Ship(T banner) {this.banner = banner; }
    public setBanner(T a) {this.banner = banner; }
    public T getBanner() {return banner; }
    public static void main(String[] args) {
        Ship<RussianBanner> ship = new Ship<RussianBanner>(new RussianBanner());
        RussianBanner banner = ship.getBanner(); // не требуется кастов
        // ship.set("Какой то текст") // Ошибка
        // ship.set(1) // Ошибка
    }
}
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 504_

[Назад к Java 6](CoreJava)