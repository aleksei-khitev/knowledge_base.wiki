# Взаимодействие с помощью wait, notify, signal, await
* [Производители и потребители (wait/notifyAll, очередь, несколько очередей)](ProducerConsumer)

## Согласование взаимодействия
Еще одна проблема многопоточнсти - это организация взаимодействия между задачами.<br/>
Аналогия: планирование проекта. Какие то задачи должны ждать, пока другие выполнятся (при строительстве дома, все подзадачи ждут заливки фундамента), а какие то уже могут выполняться паралельно (прокладка арматуры и возведение каркаса).<br/>
Ключевым аспектом взаимодействия задач является _согласование_ (_handshaking_) - обмен сигналами для установления связи между задачами.<br/>
Для решения этой задачи (помимо мьютексов), является механизм приостановки задачи до изменения некоторого внешнего состояния, которое сообщает задаче, что можно двигаться вперед. Эта идея реализуется методами `Object.wait()` и `Object.notifyAll()`. Помимо прочего, в Java SE5 добавился `Condition` с методами `await()` и `signal()`<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 957_

## wait()
Метод `wait()` позволяет дождаться изменения некоторого условия, неподконтрольного текущему методу.<br/>
Использование метода `wait()` позволяет избежать активного ожидания (кручения в цикле в ожидании какого то условия), которое приводит к неэффективному использованию ресурсов.<br/>
`wait()` приостанавливает задачу до вызова `notify()` или `notifyAll()`, при получении которых задача активизируется и проверяет изменения.<br/>
Таким образом, `wait()` предоставляет механизм синхронизации действий между задачами.<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 958_

## Блокировка и wait, sleep, yeld
Важно понимать, что при использовании `sleep()` или `yeld()` объект блокировки **не освобождается**. В то время как при использовании `wait()`, блокировка снимается.<br/>
Это важно, так как обычно изменения, ради которых может активизироваться приостановленная задача производятся другими методами.<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 958_

## wait() и продолжительность приостановки в милисекундах
Как и у `sleep()`, у `wait()` есть две формы. Одна - без аргументов, а вторая имеет аргументом продолжительность в милисекундах.<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 958_

## wait(), notify(), notifyAll() не у Thread, а у Object
Что интересно, методы `wait()`, `notify()`, `notifyAll()` принадлежат к классу `Object`, а не к классу `Thread`.<br/>
Это решение совершенно оправдано, псокольку эти методы манипулируют блокировками, которые неявно присутствуют в каждом объекте.
_Эккель Б. Философия Java. 4-е полное изд. Стр. 958_

## Где использовать wait() или notify(). IllegalMonitorStateException
_Единственное_ место, где допустимо использовать метод `wait()` - синхронизированный метод или блок (в отличии от `sleep()`, который можно использовать везде). Если вызвать `wait()` или `notify()` в несинхронизированном методу, программа скомпилируется, но привыполнении возникнет исключение `IllegalMonitorStateException`<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 958_

## wait() должен быть в цикле while
Вызов `wait()` должен быть заключен в цикл `while`, проверяющий интересующее условие потому что:
* несколько задач могут ожидать одного объекта блокировки по одной причине и первая активизировавшаяся задача может изменить ситуацию. В этом случае (если текущая задача неспособна к выполнению задачи из-за изменившейся ситуации), задача снова должна быть приостановлена
* нужно проверить, произошла ли активизация по правильной причине (при `notifyAll`) и если нет - снова вызвать `wait()`
```java
public interface TacticForBoss {
    void startOathBreakersShame();
    void oathBreakersShameEnded();
    void waitForOathBreakersShame() throws InterruptedException;
    void fullDamage() throws InterruptedException;
}
```
```java
class TacticForBossWithWaitNotify implements TacticForBoss {
    private boolean oathBreakersShameActive = false;

    public synchronized void startOathBreakersShame() {
        oathBreakersShameActive = true;
        notifyAll();
    }

    public synchronized void oathBreakersShameEnded() {
        oathBreakersShameActive = false;
        notifyAll();
    }

    public synchronized void waitForOathBreakersShame() throws InterruptedException {
        while (!oathBreakersShameActive) {
            wait();
        }
    }

    public synchronized void fullDamage() throws InterruptedException {
        while (oathBreakersShameActive) {
            wait();
        }
    }
}
```
```java
class BossAssail implements Runnable {
    private TacticForBoss tacticForBoss;

    BossAssail(TacticForBoss tacticForBoss) {
        this.tacticForBoss = tacticForBoss;
    }

    @Override
    public void run() {
        try {
            while (!Thread.interrupted()) {
                System.out.println("Клятва пошла");
                TimeUnit.MILLISECONDS.sleep(100);
                tacticForBoss.startOathBreakersShame();
                System.out.println("Пошел дамаг");
                tacticForBoss.fullDamage();
            }
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```
```java
class BossKite implements Runnable {
    private TacticForBoss tacticForBoss;

    BossKite(TacticForBoss tacticForBoss) {
        this.tacticForBoss = tacticForBoss;
    }

    @Override
    public void run() {
        try {
            while (!Thread.interrupted()) {
                tacticForBoss.waitForOathBreakersShame();
                System.out.println("Кайтим, пока не будет клятвы");
                TimeUnit.MILLISECONDS.sleep(100);
                tacticForBoss.oathBreakersShameEnded();
            }
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```
```java
public class RaidToBoss {
    public static void main(String[] args) throws InterruptedException {
        TacticForBoss tacticForBoss = getWithWaitAndNotify();
        ExecutorService executorService = Executors.newCachedThreadPool();
        executorService.execute(new BossKite(tacticForBoss));
        executorService.execute(new BossAssail(tacticForBoss));
        TimeUnit.SECONDS.sleep(2);
        executorService.shutdownNow();
    }

    private static TacticForBoss getWithWaitAndNotify() {
        return new TacticForBossWithWaitNotify();
    }
}
```
Вывод:
```
Клятва пошла
Пошел дамаг
Кайтим, пока не будет клятвы
Клятва пошла
Пошел дамаг
Кайтим, пока не будет клятвы
Клятва пошла
...
Пошел дамаг
Кайтим, пока не будет клятвы
java.lang.InterruptedException
...
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 961_

## Condition
`Condition` - несложный класс, использующий мьютекс и обеспечивающий возможность приостановки задачи вызовом `await()`.<br/>
Чтобы оповестить, что задачу можно продолжать, вызывается `signal()` или `signalAll()`<br/>
Так можно переписать пример с рейдом на босса с использованим `Lock` и `Condition`
```java
public class TacticForBossWithConditionAndLock implements TacticForBoss {
    private Lock lock = new ReentrantLock();
    private Condition condition = lock.newCondition();
    private boolean oathBreakersShameActive = false;

    public void startOathBreakersShame() {
        lock.lock();
        try {
            oathBreakersShameActive = true;
            condition.signalAll();
        } finally {
            lock.unlock();
        }
    }

    public void oathBreakersShameEnded() {
        lock.lock();
        try {
            oathBreakersShameActive = false;
            condition.signalAll();
        } finally {
            lock.unlock();
        }
    }

    public void waitForOathBreakersShame() throws InterruptedException {
        lock.lock();
        try {
            while (!oathBreakersShameActive) {
                condition.await();
            }
        } finally {
            lock.unlock();
        }
    }

    public void fullDamage() throws InterruptedException {
        lock.lock();
        try {
            while (oathBreakersShameActive) {
                condition.await();
            }
        } finally {
            lock.unlock();
        }
    }
}
```
```java
public class RaidToBoss {
    public static void main(String[] args) throws InterruptedException {
        TacticForBoss tacticForBoss = getWithLockAndCondition();
        ExecutorService executorService = Executors.newCachedThreadPool();
        executorService.execute(new BossKite(tacticForBoss));
        executorService.execute(new BossAssail(tacticForBoss));
        TimeUnit.SECONDS.sleep(2);
        executorService.shutdownNow();
    }

    private static TacticForBoss getWithLockAndCondition() {
        return new TacticForBossWithConditionAndLock();
    }
}
```
Вывод
```
Клятва пошла
Пошел дамаг
Кайтим, пока не будет клятвы
Клятва пошла
...
Пошел дамаг
Кайтим, пока не будет клятвы
java.lang.InterruptedException
```
Стоит обратить внимание на:
* `Condition` получили из `lock`
* если есть `Lock`, то `synchronized` нужно убрать
* делая `lock.lock()` обязательно сделать дальне конструкцию
```java
try {
    ...
} finally {
    lock.unlock();
}
```
* как и с `wait()`, задача должна захватить блокировку до вызовов `await()`, `signal()`, `signalAll()`<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 969_

## Пропущенный сигналы
```java
T1:
synchronized(sharedMonitor) {
    <настройка условия для T2>
    sharedMonitor.notify();
}

T2:
while(someCondition) {
    // Точка 1
    synchronized(sharedMonitor) {
        sharedMonitor.wait();
    }
}
```
_<настройка условия для T2>_ - действие, которо предотвращает вызов `wait()` потоком T2.<br/>
Допустим Т2 проверяет условие `someCondition` и обнаруживает, что оно истинно.<br/>
В точке 1 планировщи потоков может переключиться на Т1. Поток Т1 выполняет настройку, после чего вызывает `notify()`<br/>
Когда Т2 продолжает выполнение, он уже не успевает осознать, что условие изменилось, и слемо входит в `wait()`. Вызов `notify()` будет пропущен, и Т2 будет неопределенно долго ожидать сигнала, который уже был отправлен, что приведет к взаимной блокировке.<br/>
Проблема решается предотвращением ситуации гонки по переменной `someCondition`
```java
synchronized(sharedMonitor) {
    while(someCondition) {
        sharedMonitor.wait();
    }
}
```
Если теперь Т1 выполняется в первую очередь, то при возвращении управления Т2 определит, что условие изменилось, и не будет входить в `wait()`. И наоборот.<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 962_

## notify() и notifyAll()
Использование `notify()` вместо `notifyAll()` является оптимизацией. Только одна задача из многих кандидатов, ожидающих по объекту блокировки, будет активизирована вызовом `notify()`, так что при попыткеиспользования `notify()` нужно быть увереным в том, что активизируется именно та задача, которая нужна.<br/>
Кроме того, для использования `notify()` все задачи должны ожидать по одному словию. При использовании `notify()` изменение условия должно быть актуально только для одной задачи.<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 963_

## Кого активизирует notifyAll()?
`notifyAll()` активизирует только  задачи, ожидающие конкретной блокировки.<br/>
_Эккель Б. Философия Java. 4-е полное изд. Стр. 963_

## Производители и потребители
Ниже пример производителей и потребителей.<br/>
Допустим, есть один разработчик, один менеджер проекта, доска Jira и одна текущая задача.<br/>
Разработчик должен ждать, пока менеджер не создаст задачу. Как только задача создана, менеджер оповещает об этом разработчика и тот приступает к ее выполнению. Когда задача выполнена, тикет удаляется из текущих и разработчик ждет, пока менеджер не создаст новый.<br/>
Менеджер - _потребитель_, а разработчик - _потребитель_<br/>
Отличный пример кооперации задач.
```java
public class Ticket {
    private final int ticketNumber;

    Ticket(int ticketNumber) {
        this.ticketNumber = ticketNumber;
    }

    @Override
    public String toString() {
        return "Ticket{ticketNumber=" + ticketNumber + '}';
    }
}
```
```java
class ProjectManager implements Runnable {
    private final JiraBoard jiraBoard;

    ProjectManager(JiraBoard jiraBoard) {
        this.jiraBoard = jiraBoard;
    }

    @Override
    public void run() {
        try {
            while(!Thread.interrupted()) {
                synchronized (this) {
                    while (jiraBoard.getTickerInProgress() != null) {
                        wait(); // ждет, пока не закроется задача
                    }
                }
                System.out.println("PM создает тикет");
                synchronized (jiraBoard.getFreeDeveloper()) {
                    jiraBoard.setTickerInProgress(
                            new Ticket(jiraBoard.getAndIncrementNextNumber()));
                    jiraBoard.getFreeDeveloper().notifyAll();
                }
                TimeUnit.MILLISECONDS.sleep(100);
            }
        } catch (InterruptedException e) { e.printStackTrace(); }
    }
}
```
```java
class Developer implements Runnable {
    private final JiraBoard jiraBoard;

    Developer(JiraBoard jiraBoard) {
        this.jiraBoard = jiraBoard;
    }

    @Override
    public void run() {
        try {
            while(!Thread.interrupted()) {
                synchronized (this) {
                    while (jiraBoard.getTickerInProgress() == null) {
                        wait();
                    }
                }
                System.out.println("Developer взял задачу " + jiraBoard.getTickerInProgress());
                synchronized (jiraBoard.getProjectManager()) {
                    jiraBoard.finishTicketInProgress();
                    jiraBoard.getProjectManager().notifyAll();
                }
            }
        } catch (InterruptedException e) { e.printStackTrace(); }
    }
}
```
```java
public class JiraBoard {
    private final Developer freeDeveloper;
    private final ProjectManager projectManager;
    private Ticket tickerInProgress;
    private int nextNumber;

    public JiraBoard() {
        freeDeveloper = new Developer(this);
        projectManager = new ProjectManager(this);
        nextNumber = 1;
    }

    public static void main(String[] args) {
        JiraBoard jiraBoard = new JiraBoard();
        jiraBoard.startWork();
    }

    private void startWork() {
        ExecutorService executorService = Executors.newCachedThreadPool();
        executorService.execute(freeDeveloper);
        executorService.execute(projectManager);
    }

    Developer getFreeDeveloper() { return freeDeveloper; }

    ProjectManager getProjectManager() { return projectManager; }

    Ticket getTickerInProgress() { return tickerInProgress; }

    void finishTicketInProgress() { tickerInProgress = null; }

    void setTickerInProgress(Ticket tickerInProgress) { this.tickerInProgress = tickerInProgress; }

    int getAndIncrementNextNumber() { return nextNumber++; }
}
```
Вывод
```
PM создает тикет
Developer взял задачу Ticket{ticketNumber=1}
PM создает тикет
Developer взял задачу Ticket{ticketNumber=2}
PM создает тикет
...
```
Вызов `wait()` заключен в цикл `while`, который проверяет то же условие, которого и ожидает поток. Проблему в том, что в многозадачном приложении некий другой поток может вмешаться в процесс и увести тикет из-под носа, пока разработчик просыпается. Единственный безопасный подход - это _всегда_ использовать с `wait()` следующую конструкцию
```java
while(conditionIsNotMet) {
    wait();
}
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 965-968_

## Производители и потребители на очередях
Методы `wait()` и `notifyAll()` решают проблему взаимодействия задач на довольно низком уровне, с согласованием каждого взаимодействия.<br/>
во многих случаях можно подняться на более высокий уровень абстракции и решить проблему кооперации при помощи синхронизированной очереди, которая разрешает вставку и удаление только одной задачи. <br/>
Это можно реализовать используя интерфейс `java.util.concurrent.BlockingDeque`. Чаще всего используются реализации `LinkedBlockingQueue` (имеет неограниченный размер) или `ArrayBlockingQueue`(имеет ограниченный размер)<br/>
Идея в том, что очереди приостанавливают задачу-потребителя, если задача пытается получить объект из пустой очереди ивозобновляют выполнение при появлении элементов.
```java
class Developer implements Runnable {
    private final BlockingQueue<Ticket> queue;
    private int ticketKey;

    Developer(BlockingQueue<Ticket> queue) {
        this.queue = queue;
    }

    @Override
    public void run() {
        try {
            while(!Thread.interrupted()) {
                Ticket ticket = new Ticket(ticketKey++);
                queue.add(ticket);
                System.out.println("Resolved " + ticket);
                TimeUnit.MILLISECONDS.sleep(100);
            }
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```
```java
class QaEngineer implements Runnable {
    private final BlockingQueue<Ticket> queue;

    QaEngineer(BlockingQueue<Ticket> queue) {
        this.queue = queue;
    }

    @Override
    public void run() {
        try {
            while (!Thread.interrupted()) {
                Ticket ticket = queue.take();
                System.out.println("accepted " + ticket);
            }
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```
```java
class Board {
    public static void main(String[] args) throws InterruptedException {
        BlockingQueue<Ticket> queue = new LinkedBlockingQueue<>();
        ExecutorService executorService = Executors.newCachedThreadPool();
        executorService.execute(new Developer(queue));
        executorService.execute(new QaEngineer(queue));
        TimeUnit.SECONDS.sleep(2);
        executorService.shutdownNow();
    }
}
```
Вывод:
```
accepted Ticket{ticketNumber=0}
Resolved Ticket{ticketNumber=0}
Resolved Ticket{ticketNumber=1}
accepted Ticket{ticketNumber=1}
Resolved Ticket{ticketNumber=2}
accepted Ticket{ticketNumber=2}
...
Resolved Ticket{ticketNumber=19}
accepted Ticket{ticketNumber=19}
java.lang.InterruptedException: sleep interrupted
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 971_

## Производители и потребители с несколькими состояниями на нескольких очередях
```java
enum TicketState {
    OPEN, IN_PROGRESS, RESOLVED, ACCEPTED
}
```
```java
class Ticket {
    private final int ticketNumber;
    private TicketState state;

    Ticket(int ticketNumber) {
        this.ticketNumber = ticketNumber;
        state = TicketState.OPEN;
    }

    void setState(TicketState state) { this.state = state; }

    @Override
    public String toString() {
        return "Ticket{ticketNumber=" + ticketNumber + ", state=" + state + '}';
    }
}
```
```java
class ProjectManager implements Runnable {
    private final BlockingQueue<Ticket> queueForDevelopment;
    private int nextKey = 1;

    ProjectManager(BlockingQueue<Ticket> queueForDevelopment) {
        this.queueForDevelopment = queueForDevelopment;
    }

    @Override
    public void run() {
        try {
            while (!Thread.interrupted()) {
                Ticket ticket = new Ticket(nextKey++);
                System.out.println("Opened " + ticket);
                queueForDevelopment.add(ticket);
                TimeUnit.MILLISECONDS.sleep(200);
            }
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```
```java
class Developer implements Runnable {
    private final BlockingQueue<Ticket> queueForDevelopment;
    private final BlockingQueue<Ticket> queueForQa;

    Developer(BlockingQueue<Ticket> queueForDevelopment, BlockingQueue<Ticket> queueForQa) {
        this.queueForDevelopment = queueForDevelopment;
        this.queueForQa = queueForQa;
    }

    @Override
    public void run() {
        try {
            while (!Thread.interrupted()) {
                Ticket ticket = queueForDevelopment.take();
                ticket.setState(TicketState.IN_PROGRESS);
                System.out.println("Development started for " + ticket);
                TimeUnit.MILLISECONDS.sleep(100);
                ticket.setState(TicketState.RESOLVED);
                System.out.println("Resolved " + ticket);
                queueForQa.add(ticket);

            }
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```
```java
class QaEngineer implements Runnable {
    private final BlockingQueue<Ticket> queueForQa;

    QaEngineer(BlockingQueue<Ticket> queueForQa) {
        this.queueForQa = queueForQa;
    }

    @Override
    public void run() {
        try {
            while (!Thread.interrupted()) {
                Ticket ticket = queueForQa.take();
                ticket.setState(TicketState.ACCEPTED);
                System.out.println("Test complete for " + ticket);
            }
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```
```java
public class Jira {
    public static void main(String[] args) throws InterruptedException {
        BlockingQueue<Ticket> queueForDevelopment = new LinkedBlockingQueue<>();
        BlockingQueue<Ticket> queueForQa = new LinkedBlockingQueue<>();
        ExecutorService executorService = Executors.newCachedThreadPool();
        executorService.execute(new ProjectManager(queueForDevelopment));
        executorService.execute(new Developer(queueForDevelopment, queueForQa));
        executorService.execute(new QaEngineer(queueForQa));
        TimeUnit.SECONDS.sleep(2);
        executorService.shutdownNow();
    }
}
```
Вывод:
```
Opened Ticket{ticketNumber=1, state=OPEN}
Development started for Ticket{ticketNumber=1, state=IN_PROGRESS}
Resolved Ticket{ticketNumber=1, state=RESOLVED}
Test complete for Ticket{ticketNumber=1, state=ACCEPTED}
Opened Ticket{ticketNumber=2, state=OPEN}
Development started for Ticket{ticketNumber=2, state=IN_PROGRESS}
Resolved Ticket{ticketNumber=2, state=RESOLVED}
...
Resolved Ticket{ticketNumber=10, state=RESOLVED}
Test complete for Ticket{ticketNumber=10, state=ACCEPTED}
java.lang.InterruptedException
```
_Эккель Б. Философия Java. 4-е полное изд. Стр. 973_

[Назад к многопточности](MultiThreading)