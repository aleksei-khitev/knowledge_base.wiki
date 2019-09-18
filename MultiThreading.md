# Многопоточноть
## Планировщик потоков Java
Подсистема механизма потоков Java, которая переключает процессор с одного потока на другой<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 894_

## Идея Thread.yield()
Вызов статического метода `Thread.yield()` внутри `run()` означает рекомендацию для планировщика потоков переключиться на что нибудь еще. ("Важная часть моей задачи выполнена,и сейчас было бы неплохо переключиться на другую задачу")<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 894_

## Runnable.run() запустить на потоковое выполнение
Класс, производный от Runnable, должен содержать метод `run()`, но ничего особенного в этом методе нет - он не обладет "встроенными" потоковыми способностями. Чтобы добиться потокового выполнения, необходимо явно присоединить задачу к потоку.<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 894_

## Runnable в конструкторе Thread и запуск
Конструктору `Thread` необходим только объект `Runnable`.<br/>
Метод `start()` объекта `Thread` выполняет необходимую инициализацию потока, после чего вызывает метод `run()` объекта `Runnable` для запуска задачи в новом потоке
```java
public class SimpleRunnable implements Runnable {
    @Override
    public void run() {
        IntStream.range(0, 5).forEach(index -> {
            System.out.println(Thread.currentThread().getId() + ": current iteration is: " + index);
            Thread.yield();
        });
    }
}

```
```java
    public static void main(String[] args) {
        Thread thread = new Thread(new SimpleRunnable());
        thread.start();
        System.out.println("Main method is waiting for all iterations in SimpleRunnable");
    }
```
Вывод
```
Main method is waiting for all iterations in SimpleRunnable
10: current iteration is: 0
10: current iteration is: 1
10: current iteration is: 2
10: current iteration is: 3
10: current iteration is: 4
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 895_

## Executor как альтернатива Thread, ExecutorService
Объекты, реализующие интерфейс `Executor`, появившиеся в Java SE5 в `java.util.concurrent`, значительно упрощают паралельное программировани и управляют объектами `Thread` за разработчика.<br/>
Они образуют дополнительную логическую прослойку между клиентом и исполняемой задаче. Вместо того чтобы запускать задачу напрямую, клиент поручает это промежуточному объекту. Объект `Executor` позволяет управлять выполнением асинхронных задач без явного управления жизненным циклом. Этот механизм рекомендуется применять в Java5/6<br/>
Объект `ExecutorService` реализует `Executor` умеет строить контекст для выполнения объектов `Runnable`. Он создается через статический метод в `Executors`. `CachedThreadPull` создает один поток для каждой задачи.
```java
    public static void main(String[] args) {
        ExecutorService executorService = Executors.newCachedThreadPool();
        IntStream.range(0, 3).forEach(index -> executorService.execute(new SimpleRunnable()));
    }
```
Вывод
```
12: current iteration is: 0
12: current iteration is: 1
12: current iteration is: 2
12: current iteration is: 3
12: current iteration is: 4
10: current iteration is: 0
11: current iteration is: 0
10: current iteration is: 1
10: current iteration is: 2
10: current iteration is: 3
10: current iteration is: 4
11: current iteration is: 1
11: current iteration is: 2
11: current iteration is: 3
11: current iteration is: 4
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 896-897_

## Executor.shutdown()
Вызов `shutdown` предотвращает отправку новых задач объекту `Executor`. Текущий поток продолжает выполнять все задачи, отправленные до вызова `shutdown()`. Программа завершается сразу же после завершения всех задач, переданных `Executor`
_Эккель Б. Философия Java. 4-е полное изд. Стр. 897_
[Назад к Java6](CoreJava)