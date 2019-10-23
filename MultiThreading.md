# Многопоточноть
* [Планировщик потоков, yield,sleep,join](ThreadPlannerYieldSleepJoin)
* [Runnable, Callable, Thread, Executor, Приоритеты, демоны](RunnableCallableThreadExecutor)
* [Совместное использование ресурсов](SharedAccessToResources)
* [Состояния потока, прерывание](ThreadStatesAndInterrupting)
* [Взаимодействие с помощью wait, notify, signal, await](InteractionWithWaitNotifySignalAwait)
* [Компоненты java.util.concurrent.library](ConcurrentLibraryComponents)
* [Структуры данных java.util.concurrent](ConcurrentDataStructures)
* [Производители и потребители (wait/notifyAll, очередь, несколько очередей)](ProducerConsumer)
* [Fork/Join Framework (Java 7)](ForkJoinFramework)
* [CompletableFuture (Java 8)](CompletableFuture)
* [Производительность](MultythreadPerformance)

## Группы потоков
Группа потоков (thread group) хранит совокупность потоков<br/>
_"Группы потоков лучше всего рассматривать как неудачный эксперимент. Просто не обращайте внимания на их существование"_ Джошуа Блох<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 916_

## Перехват исключений
В Java SE5 появился новый интерфейс `Thread.UncaughtExceptionHandler`, который позволяет связать с каждым объектом `Thread` обработчик исключения. Метод `Thread.UncaughtExceptionHandler.uncaughtException()` вызывается автоматичекски тогда, когда поток собирается пректатить свое существование из-а неперехваченного исключения.
```java
public class RunnableWithThrowingException implements Runnable {
    @Override
    public void run() {
        throw new RuntimeException("Попробуй поймать меня");
    }
}
```
Ситуация, когда мы **не** используем `Thread.UncaughtExceptionHandler`
```java
public static void main(String[] args) {
    Thread thread = new Thread(new RunnableWithThrowingException());
    try {
        thread.start();
    } catch (Exception e) {
        System.out.println("Я поймал!)");
    }
}
```
Вывод
```
Exception in thread "Thread-0" java.lang.RuntimeException: Попробуй поймать меня
	at ru.akhitev.kb.java6.multithreading.uncaught_exception_handler.RunnableWithThrowingException.run(RunnableWithThrowingException.java:6)
	at java.lang.Thread.run(Thread.java:748)
```
Ситуация, когда мы **не** используем `Thread.UncaughtExceptionHandler`
```java
public static void main(String[] args) {
    Thread thread = new Thread(new RunnableWithThrowingException());
    thread.setUncaughtExceptionHandler(new ExceptionHandler());
    thread.start();
}

private static class ExceptionHandler implements Thread.UncaughtExceptionHandler {

    @Override
    public void uncaughtException(Thread t, Throwable e) {
        System.out.println("Теперь точно поймал\n-----");
        e.printStackTrace();
    }
}
```
Вывод
```
Теперь точно поймал
-----
java.lang.RuntimeException: Попробуй поймать меня
	at ru.akhitev.kb.java6.multithreading.uncaught_exception_handler.RunnableWithThrowingException.run(RunnableWithThrowingException.java:6)
	at java.lang.Thread.run(Thread.java:748)
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 917-918_

## Обстоятельства при которых возникновения взаимной блокировки
* взаимное исключение. по краней мере один ресурс =, используемый потоками не должен быть разделяемым (одной палочкой не могут есть два философа одновременно)
* по крайней мере один процесс должен удерживать ресурс и ожидать выделения ресурса, в настоящее время удерживаемого другим ресурсом
* ресурс нельзя насильно отбирать у процесса. Все процессы должны освобождать ресурсы естественным путем
* должно произойти круговое ожидание, когда процесс ожидает ресурс, занятый другим процессом, ожидающим ресурс, удерживаемый первым процессом

_Эккель Б. Философия Java. 4-е полное изд. Стр. 980_

[Назад к Java6](CoreJava)