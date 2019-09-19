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

## Ссылка на Thread и уборщик мусора
При создании объектов `Thread` метод `main()` не сохраняет ссылк на них. Обычный объект в такой ситуации немедленно стал бы кандидатом на уничтожение уборщиком мусора, но к `Thread` это не относится.<br/>
Каждый объект `Thread` "регистрируется", так что ссылка на него хранится где то в системе, и уборщик мусора не тронет его до того момента, когда метод `run()` не завершится, а задача прекратит существование.<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 896_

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
```java
    public static void main(String[] args) {
        ExecutorService executorService = Executors.newCachedThreadPool();
        IntStream.range(0, 2).forEach(index -> executorService.execute(new SimpleRunnable()));
        executorService.shutdown();
        executorService.execute(new SimpleRunnable());
        executorService.execute(new SimpleRunnable());
        System.out.println("The end of main");
    }
```
Вывод
```
Exception in thread "main" java.util.concurrent.RejectedExecutionException: Task ru.akhitev.kb.java6.multithreading.SimpleRunnable@65ab7765 rejected from java.util.concurrent.ThreadPoolExecutor@1b28cdfa[Shutting down, pool size = 2, active threads = 2, queued tasks = 0, completed tasks = 0]
	at java.util.concurrent.ThreadPoolExecutor$AbortPolicy.rejectedExecution(ThreadPoolExecutor.java:2063)
	at java.util.concurrent.ThreadPoolExecutor.reject(ThreadPoolExecutor.java:830)
11: current iteration is: 0	at java.util.concurrent.ThreadPoolExecutor.execute(ThreadPoolExecutor.java:1379)

	at ru.akhitev.kb.java6.multithreading.ExecutorShutdown.main(ExecutorShutdown.java:12)
10: current iteration is: 0
11: current iteration is: 1
10: current iteration is: 1
11: current iteration is: 2
10: current iteration is: 2
11: current iteration is: 3
10: current iteration is: 3
11: current iteration is: 4
10: current iteration is: 4

Execution failed for task ':ExecutorShutdown.main()'.
> Process 'command '/opt/java/jdk1.8.0_161/bin/java'' finished with non-zero exit value 1
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 897_

[Назад к Java6](CoreJava)