# Компоненты java.util.concurrent.library
## CountDownLatch
Класс предназначен для синхронизации одной илинескольких задач, ожидающих завершения набора операций выполняемых другими задачами.<br/>
Объект `CountDownLatch` получает исходное значение счетчика, и любая задача, вызывающая `await()` для этого объекта, блокируется до тех пор, пока счетчик не уменьшится до нуля. Другие задачи могут вызывать `countDown()` для объекта, чтобы уменьшить счетчик (предположительно до момента, когда заача завершит работу)<br/>
Задачи, вызывающие `countDown()` не блокируются при вызове. Только вызов `await()` блокируется до момента, когда счетчик уменьшится до нуля.<br/>
**Идея:** есть задачи, который должны выполнятся только после выполнения других нескольких задач (`n`). Создается `CountDownLatch` со значением `n`. Задачи, которые должны ожидать, вызывают `await()`, а задачи, от которых зависят первые - `CountDown()`
`CountDownLatch` спроектирован для **одноразового** использования - сбросить его уже невозможно.
```java
class Tank implements Runnable {
    private final CountDownLatch countDownLatch;

    Tank(CountDownLatch countDownLatch) {
        this.countDownLatch = countDownLatch;
    }

    @Override
    public void run() {
        try {
            System.out.println("Tank: generating agro");
            TimeUnit.MILLISECONDS.sleep(100);
            countDownLatch.countDown();
            System.out.println("Tank: Ok, Boss and adds on me");
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```
```java
@Override
public class Captain implements Runnable {
...
    @Override
    public void run() {
        try {
            System.out.println("Captain: placing mark");
            System.out.println("Captain: placing banner");
            System.out.println("Captain: buffing");
            System.out.println("Captain: starting oath breakers");
            TimeUnit.MILLISECONDS.sleep(100);
            countDownLatch.countDown();
            System.out.println("Captain: I've finished!");
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```
```java
public class LoreMaster implements Runnable {
...
    @Override
    public void run() {
        try {
            System.out.println("Lore Master: debuffing");
            System.out.println("Lore Master: buffing");
            System.out.println("Lore Master: controlling");
            TimeUnit.MILLISECONDS.sleep(100);
            countDownLatch.countDown();
            System.out.println("Lore Master: I've finished!");
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```
```java
public class Champion implements Runnable {
...
    @Override
    public void run() {
        try {
            System.out.println("Champion: Waiting");
            countDownLatch.await();
            System.out.println("Champion: Fight!!!");
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```
```java
public class Hunter implements Runnable {
...
    @Override
    public void run() {
        try {
            System.out.println("Hunter: Waiting");
            countDownLatch.await();
            System.out.println("Hunter: Fight!!!");
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```
```java
public class Raid {
    public static void main(String[] args) {
        // ждем агро танка, бафы/дебафы/контроль от рц и хм
        CountDownLatch countDownLatch = new CountDownLatch(3);
        ExecutorService executorService = Executors.newCachedThreadPool();
        executorService.execute(new Hunter(countDownLatch));
        executorService.execute(new Champion(countDownLatch));
        executorService.execute(new Tank(countDownLatch));
        executorService.execute(new Captain(countDownLatch));
        executorService.execute(new LoreMaster(countDownLatch));
        executorService.shutdown();
    
```
Вывод:
```
Hunter: Waiting
Champion: Waiting
Tank: generating agro
Captain: placing mark
Captain: placing banner
Captain: buffing
Captain: starting oath breakers
Lore Master: debuffing
Lore Master: buffing
Lore Master: controlling
Tank: Ok, Boss and adds on me
Captain: I've finished!
Lore Master: I've finished!
Hunter: Fight!!!
Champion: Fight!!!
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 983_

## CyclicBarrier
Класс `CyclicBarrier` используется в тех ситуациях, когда нужно создать группу паралельно работающих задач, а затем дождаться завершения, прежде чем переходить к следующему шагу (отдаленно напоминает `join()`).<br/>
Все задачи останавливаются у барьра, чтобы потом дружно двинуться вперед.<br/>
В отличии от `CountDownLatch`, `CyclicBarrier` многоразовый.
```java
class Participant implements Runnable {
    private final int number;
    private final CyclicBarrier barrier;

    Participant(int number, CyclicBarrier barrier) {
        this.number = number;
        this.barrier = barrier;
    }

    @Override
    public void run() {
        try {
            System.out.println(number + ": готов к старту.");
            barrier.await();
            System.out.println(number + ": побежал!");
        } catch (InterruptedException | BrokenBarrierException e) {
            e.printStackTrace();
        }
    }
}
```
```java
public class HeroRace {
    private static final int SQUAD_MEMBER_COUNT = 5;
    public static void main(String[] args) throws InterruptedException {
        CyclicBarrier barrier = prepareCyclicBarrier();
        ExecutorService executorService = Executors.newCachedThreadPool();
        for (int i = 0; i<10; i++) {
            executorService.execute(new Participant(i, barrier));
            TimeUnit.MILLISECONDS.sleep(50);
        }
        executorService.shutdown();
    }

    private static CyclicBarrier prepareCyclicBarrier() {
        return new CyclicBarrier(SQUAD_MEMBER_COUNT, ()-> {
            System.out.println("На старт!");
            System.out.println("Внимание!");
            System.out.println("Марш!");
        });
    }
}
```
Вывод:
```
0: готов к старту.
1: готов к старту.
2: готов к старту.
3: готов к старту.
4: готов к старту.
На старт!
Внимание!
Марш!
4: побежал!
0: побежал!
2: побежал!
1: побежал!
3: побежал!
5: готов к старту.
6: готов к старту.
7: готов к старту.
8: готов к старту.
9: готов к старту.
На старт!
Внимание!
Марш!
9: побежал!
5: побежал!
8: побежал!
7: побежал!
6: побежал!
```
Для `CyclicBarrier` можно назначить барьерное действие - то, что будет выполнено при достижении условия. (в этом примере, это "На старт! Внимание! Марш!") Оно передается вторым аргументом.<br/>
После того, как барьер "опущен", счетчик автоматичеаки скидывается и следующие потоки снова входят в барьер с тем же лимитом, как видно в примере.
_Эккель Б. Философия Java. 4-е полное изд. Стр. 985-987_

## DelayQueue
`DelayQueue` - это неограниченная очередь `BlockingQueue` объектов, реализующих интерфейс `Delayed`.<br/>
Объект может быть извлечен из очереди только по истечении назначенной задержки. Очередь сортируется таким образом, что в ее начале размещается объект, с момента истечения задержки которого прошло наибольшее время.<br/>
Можно сказать, что речь идет о формировании задач по степени неотложности. Получается разновидность приоритетной очереди<br/>
Если ни у одного элемента задержка не прошла, начальный элемент остутствует, и вызов `poll()` вернет `null` (по этой причине нельзя помещать элементы `null`)
```java
public class DelayedTask implements Delayed {
    private final int id;
    private long startTime;

    DelayedTask(int id, long startTime) {
        this.id = id;
        this.startTime = startTime;
    }

    @Override
    public long getDelay(TimeUnit unit) {
        long diff = startTime - System.currentTimeMillis();
        return unit.convert(diff, TimeUnit.MILLISECONDS);
    }

    @Override
    public int compareTo(Delayed o) {
        return Comparator
                .comparingLong(DelayedTask::getStartTime)
                .compare(this, ( DelayedTask) o);
    }

    long getStartTime() {
        return startTime;
    }

    @Override
    public String toString() { return "DelayedTask{ id=" + id + ", startTime=" + startTime + '}'; }
}
```
```java
class DelayedTaskExecutor implements Runnable {
    private final DelayQueue<DelayedTask> queue;

    DelayedTaskExecutor(DelayQueue<DelayedTask> queue) {
        this.queue = queue;
    }

    @Override
    public void run() {
        try {
            while (!Thread.interrupted()) {
                DelayedTask task = queue.take();
                System.out.println("Выполнена задача " + task);
            }
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```
```java
public class QueueLauncher {
    public static void main(String[] args) {
        DelayQueue<DelayedTask> queue = new DelayQueue<>();
        ExecutorService executorService = Executors.newCachedThreadPool();
        executorService.execute(new DelayedTaskExecutor(queue));
        queue.add(new DelayedTask(3, 100));
        queue.add(new DelayedTask(1, 70));
        queue.add(new DelayedTask(4, 110));
        executorService.shutdown();
    }
}
```
Вывод
```
Выполнена задача DelayedTask{ id=1, startTime=70}
Выполнена задача DelayedTask{ id=3, startTime=100}
Выполнена задача DelayedTask{ id=4, startTime=110}
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 987_

## PriorityBlockingQueue
По сути это приоритетная очередь с блокирующими операциями выборки.
```java

```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 989_

[Назад к Многопоточности](MultiThreading)