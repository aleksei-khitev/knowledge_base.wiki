# Многопоточноть
* [Планировщик потоков, yield,sleep,join](ThreadPlannerYieldSleepJoin)
* [Runnable, Callable, Thread, Executor](RunnableCallableThreadExecutor)

## Планировщик потоков Java
Подсистема механизма потоков Java, которая переключает процессор с одного потока на другой<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 894_

## Немного о реализации потоковой модели
Потоковая модель Java основана на низкоуровневых _p-потоках_ (_pthreads_, POSIX) из языка C<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 913_

## Идея Thread.yield()
Вызов статического метода `Thread.yield()` внутри `run()` означает рекомендацию для планировщика потоков переключиться на что нибудь еще. ("Важная часть моей задачи выполнена,и сейчас было бы неплохо переключиться на другую задачу")<br/>
Это всего лишь _рекомендация_. Нет гараний, что планировщик к ней "прислуается".<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 894, 904_

## Thread.sleep()
Для управления потоками также можно воспользоваться методом `sleep()`, который переводит поток состояния ожидания на заданный промежуток времени.<br/>
В Java SE5 появилась новая версия `sleep()`, входящая в класс `TimeUnit`. Она делает код более понятным, посколько позволяет задать единицы времени для задерки `sleep()`<br/>
Вызов `sleep()` может выдавать исключение `InterruptedException`
```java
public class RunnableWithSleep implements Runnable {
    @Override
    public void run() {
        System.out.println(Thread.currentThread().getId() + " started working");
        try {
            Thread.sleep(100);
            System.out.println(Thread.currentThread().getId() + " проснулся после Thread.sleep()");
            TimeUnit.MILLISECONDS.sleep(100);
            System.out.println(Thread.currentThread().getId() + " проснулся после TimeUnit.MILLISECONDS.sleep()");
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```
```java
public static void main(String[] args) {
    Executor executor = Executors.newCachedThreadPool();
    IntStream.range(0, 2).forEach(index -> executor.execute(new RunnableWithSleep()));
}
```
Вывод
```
10 started working
11 started working
10 проснулся после Thread.sleep()
11 проснулся после Thread.sleep()
10 проснулся после TimeUnit.MILLISECONDS.sleep()
11 проснулся после TimeUnit.MILLISECONDS.sleep()
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 900_

## Присоединение к потоку через Thread.join(), isAlive() в этом случае
Каждый поток может вызвать `join()`, чтобы дождаться завершения другого потока перед своим продолжением. В таком случае, поток, который вызвал `join()` приостанавливается и метод `isAlive()` вернет `false`<br/>
Вызвать `join()` можно также с тайм-аутом (в милисекундах). В этом случае, если целевой поток не окончит работу до тайм-аута, управление все равно вернется к инициатору.<br/>
Метод `join()` может быть прерван вызовом метода `interrupt()`, поэтому требуется `try-catch`<br/>
`CyclicBarrier` может оказаться интереснее, чем `join()`
```java
public class Sleeper extends Thread {
    @Override
    public void run() {
        try {
            System.out.println(getId() + "(Sleeper) начал работу");
            sleep(2000);
            System.out.println(getId() + "(Sleeper) окончил работу");
        } catch (InterruptedException e) { // из-за sleep
            System.out.println(getId() + "(Sleeper) был прерван");
        }
    }
}
```
```java
public class Joiner extends Thread {
    private Thread sleeper;

    public Joiner(Thread sleeper) {
        this.sleeper = sleeper;
    }

    @Override
    public void run() {
        try {
            System.out.println(getId() + "(Joiner) начал работу");
            sleeper.join();
            System.out.println(getId() + "(Joiner) окончил работу");
        } catch (InterruptedException e) {
            System.out.println(getId() + "(Joiner) был прерван");
        }
    }
}
```
```java
public static void main(String[] args) {
    Thread sleeper = new Sleeper();
    Thread joiner = new Joiner(sleeper);
    sleeper.start();
    joiner.start();
}
```
Вывод
```
10(Sleeper) начал работу
11(Joiner) начал работу
10(Sleeper) окончил работу
11(Joiner) окончил работу
```
Если прервать `Sleeper`
```java
public static void main(String[] args) {
    Thread sleeper = new Sleeper();
    Thread joiner = new Joiner(sleeper);
    sleeper.start();
    joiner.start();
    sleeper.interrupt();
}
```
Вывод
```
10(Sleeper) начал работу
10(Sleeper) был прерван
11(Joiner) начал работу
11(Joiner) окончил работу
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 914_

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

## CachedThreadPool
Объект `CachedThreadPool` обычно создает столько потоков,сколько требуется во время выполнения программы, после чего перестает создавать новые потоки и повторно использует уже существующие.<br/>
Самый разумный вариант `Executor`. Только при возникновении проблем можно подумать о переключении на `FixedThreadPool`<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 898_

## FixedThreadPool
При использовании `FixedThreadPool` высокозатратное создание потоков выполняется один раз (в самом начале),поэтому количество потоков ограничивается. Такая схема экономит время, потому что не нужно многократно "платить" за создание потокоа каждой задачи.<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 898_

## SingleThreadExecutor
Объект `SingleThreadExecutor` работает, как `FixedThreadPool`, использующий всего один поток.Может пригодится для выполнения длительных задач (вроде прослушивания подключения) или мелких задач (к примеру, диспетчеризация событий)<br/>
Он также предоставляет гарантию, которая не предоставляется другими видами пулов: невозможность одновременного выполнения двух задач.<br/>
Если объект `SingleThreadPool` получает более одной задачи, то эти задачи ставятся в очередь. Каждая задача выполняется до завершения, после чего запускается следующая задача. При этом они используют один поток.<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 898_

## Callable для возврата Future и ExecutorService.submit()
Объект `Runnable` представляет отдельную задачу, которая выполняет некую работу, но не возвращает значения. Если нужно, чтобы при завершении задачи возвращалось значение, нужно реализовать интерфейс `Callable` вместо `Runnable`<br/>
Интерфейс `Callable`, появившийся в Java SE5, является обощением с параметром-типом, представляющим возвращаемое значение метода `call()` (вместо `run()`), а для его активизации должен использоваться метод `ExecutorService.submit()`<br/>
```java
private static List<Future<String>> results;

public static void main(String[] args) {
    results = new ArrayList<>();
    submitCallables();
    printCallableResults();
}

private static void submitCallables() {
    ExecutorService executor = Executors.newCachedThreadPool();
    for (int i = 0; i < 3; i++) {
        Future<String> result = executor.submit(new SimpleCallable());
        results.add(result);
    }
}

private static void printCallableResults() {
    for (Future<String> result : results) {
        try {
            System.out.println(result.get());
        } catch (InterruptedException | ExecutionException e) {
            e.printStackTrace();
        }
    }
}
```
```
Результат потока 10
Результат потока 11
Результат потока 12
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 899_

## Future.isDone() для проверки готовности и get() для блокировки и получения
Метод `submit()` создает объект `Future`, параметризованный по конкретному типу результата, возвращаемого `Callable`.<br/>
К `Future`можно обратится с запросом `isDone()`, чтобы проверить, не завершилась ли задача. Когда задача завершится и у нее появится результат, можно вызвать метод `get()` для получения этого результата.<br/>
Метод `get()` можно вызвать и без проверки `isDone()`, но тогда `get()` блокируется до готовности результата.<br/>
Чтобы избежать блокировки, можно вызвать `get()` с тайм-аутом или выполнить предварительную проверку методом `isDone()`<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 900_

## Создание потокачерез наследование от Thread
Можно отнаследоваться от `Thread`, переопределить `run()` и получить полноценынй поток.<br/>
В этом случае, такие методы, как `getId()`, `sleep()` и прочие будут доступны сразу (без `Thread.currentThread()`)<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 908_

## Приоритеты
_Приоритет_ (`priority`) поока показывает планировщику, насколько важет этот поток.<br/>
Хотя порядок обращения процессора к существующему набору потоков и не детерминирован, если существует несколько приостановленных потоков, одновременноожидающих запуска, планировщик сначала запустит поток с большим приоритетом.<br/>
Приоритеты задаются методом `setPriority()` и читаются методом `getPriority()`<br/>
Приоритет задается в начале метода `run()` (для `Runnable`).<br/>
Задавать его **в конструкторе бессмысленно**, так как объект `Executor` в этот момент еще не начал выполнение задачи
```java
public class RunnableWithPriority implements Runnable {
    private final int priority;

    public RunnableWithPriority(int priority) {
        this.priority = priority;
    }

    @Override
    public void run() {
        Thread.currentThread().setPriority(priority);
        System.out.println("Поток [" +
                Thread.currentThread().getId() + "] с приоритетом [" +
                priority + "]");
        try {
            TimeUnit.MILLISECONDS.sleep(100);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println("Поток " + Thread.currentThread().getId() + " продолжен");
    }
}
```
```java
public static void main(String[] args) {
    Executor executor = Executors.newCachedThreadPool();
    IntStream.range(Thread.MIN_PRIORITY, Thread.MAX_PRIORITY)
            .forEach(index -> executor.execute(new RunnableWithPriority(index)));
}
```
В пакете JDK предусмотрено 10 уровней приоритетов, однако это не слишком хорошо согласуется с большинством операционных систем. К примеру в Windows 2000 имеется 7 классов приоритетов.<br/>
Максимальный и минимальный приоритет можно получить из констант `Thread.MIN_PRIORITY` и `Thread.MAX_PRIORITY`<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 902-904_

## Потоки-демоны
Поток-демон (daemon) предоставляет некоторые общие услуги в фоновом режиме, пока выполняет программа, но не является ее неотъемлмой частью.<br/>
Если существую работающие потоки не-демоны, программа продолжает работу, а если существуют работающие потоки демоны - программа может завершиться.<br/>
Чтобы узнать, является ли поток демоном . нужно вызвать метод `isDaemon()`<br/>
Устанавливать признак демона (`setDaemon()`) нужно у объекта `Thread`, а не внутри `Runnable`<br/>
При таком объявлении выбрасывается исключение
```java
public class RunnableForDaemon implements Runnable {
    @Override
    public void run() {
        Thread.currentThread().setDaemon(true);
        System.out.println("daemon is working");
    }
}
```
```java
public static void main(String[] args) {
    Thread thread = new Thread(new RunnableForDaemon());
    thread.start();
}
```
Вывод
```
Exception in thread "Thread-0" java.lang.IllegalThreadStateException
	at java.lang.Thread.setDaemon(Thread.java:1359)
	at ru.akhitev.kb.java6.multithreading.daemon.RunnableForDaemon.run(RunnableForDaemon.java:6)
	at java.lang.Thread.run(Thread.java:748)
```
Корректно так:
```java
public class RunnableForDaemon implements Runnable {
    @Override
    public void run() {
        System.out.println("daemon is working");
    }
}
```
```java
public static void main(String[] args) throws InterruptedException {
    Thread thread = new Thread(new RunnableForDaemon());
    thread.setDaemon(true);
    thread.start();
    TimeUnit.MILLISECONDS.sleep(100);
}
```
Вывод
```
daemon is working
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 904, 906_

## Потоки демоны/не-демоны и блок finally
Потоки демоны завершают свои методы `run()` без выполнения блока `finally`<br/>
Имеется ввиду ситуация, когда основной метод завершил работы и потоки демоны принудительно завершаются после этого.<br/>
Если поток демон успевает отработать до завершения основного потока, то блок `finally` отработает нормально.
```java
public class RunnableForDaemon implements Runnable {
    @Override
    public void run() {
        try {
            System.out.println("Processing daemon");
            TimeUnit.MILLISECONDS.sleep(100);
        } catch (InterruptedException e) {
            e.printStackTrace();
        } finally {
            System.out.println("finally");
        }
    }
}
```
При запуске, как не-демона
```java
public static void main(String[] args) throws InterruptedException {
    Thread thread = new Thread(new RunnableForDaemon());
    thread.start();
    TimeUnit.MILLISECONDS.sleep(10);
}
```
Вывод
```
Processing daemon
finally
```
При запуске, как демона
```java
public class ThreadForDaemon {
    public static void main(String[] args) throws InterruptedException {
        Thread thread = new Thread(new RunnableForDaemon());
        thread.setDaemon(true);
        thread.start();
        TimeUnit.MILLISECONDS.sleep(10);
    }
}
```
Вывод
```
Processing daemon
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 907_

## Группы потоков
Группа потоков (thread group) хранит совокупность потоков<br/>
_"Группы потоков лучше всего рассматривать как неудачный эксперимент. Просто не обращайте внимания на их существование"_ Джошуа Блох<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 916_

[Назад к Java6](CoreJava)