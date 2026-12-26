# Implementing Multithreading for Concurrent Code Execution

### 1. Overview

Java supports concurrent programming through its threading model and concurrency APIs.

A thread is an independent path of execution within a process. Multiple threads can execute concurrently, sharing the same process memory and resources.

Java provides several mechanisms for concurrent programming:

* `Thread` and `Runnable`
* Thread lifecycle and scheduling
* Synchronization and intrinsic locks
* `volatile` and the Java Memory Model
* Thread communication using `wait()`, `notify()` and `notifyAll()`
* Explicit locks and conditions
* Atomic variables
* Concurrent collections
* Executor services and thread pools
* `Future` and `CompletableFuture`
* Fork/Join framework
* Virtual threads

This domain focuses on understanding thread behavior, avoiding race conditions, coordinating concurrent tasks and using Java concurrency APIs correctly.

***

### 2. Processes and Threads

A process is an executing program with its own memory space and system resources.

A thread is an execution unit within a process.

Multiple threads in the same process generally share:

* Heap memory.
* Static variables.
* Objects.
* Process resources.

Each thread has its own:

* Stack.
* Local variables stored in stack frames.
* Execution state.
* Program counter and thread-specific runtime information.

Example:

```
public class Example {
    public static void main(String[] args) {
        Thread first = new Thread(() ->
            System.out.println("First thread"));

        Thread second = new Thread(() ->
            System.out.println("Second thread"));

        first.start();
        second.start();
    }
}
```

The two threads may execute in either order.

Possible output:

```
First thread
Second thread
```

Or:

```
Second thread
First thread
```

Do not assume a particular execution order unless synchronization or another ordering guarantee establishes it.

#### 2.1 Concurrency vs Parallelism

**Concurrency** means multiple tasks make progress during overlapping periods.

**Parallelism** means multiple tasks execute simultaneously, typically on different processor cores.

A program can be concurrent without executing tasks in parallel.

For example, a single-core processor can switch between multiple threads, allowing them to make progress through time-sharing.

***

### 3. Creating Threads

Java provides multiple ways to create and execute tasks.

#### 3.1 Extending the Thread Class

A class can extend `Thread` and override its `run()` method.

```
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Running in another thread");
    }
}

public class Example {
    public static void main(String[] args) {
        MyThread thread = new MyThread();
        thread.start();
    }
}
```

Calling `start()` causes the JVM to schedule the thread for execution.

#### 3.2 Implementing Runnable

`Runnable` is a functional interface with one abstract method:

```
void run();
```

Example:

```
class MyTask implements Runnable {
    @Override
    public void run() {
        System.out.println("Task executing");
    }
}

public class Example {
    public static void main(String[] args) {
        Thread thread = new Thread(new MyTask());
        thread.start();
    }
}
```

A lambda can also be used:

```
Thread thread = new Thread(() ->
    System.out.println("Task executing"));

thread.start();
```

#### 3.3 Implementing Callable

`Callable<V>` is similar to `Runnable`, but it:

* Returns a result.
* Can throw checked exceptions.

Its abstract method is:

```
V call() throws Exception;
```

Example:

```
Callable<Integer> task = () -> {
    return 10 + 20;
};
```

A `Callable` is typically submitted to an `ExecutorService`.

```
ExecutorService executor = Executors.newSingleThreadExecutor();

try {
    Future<Integer> future = executor.submit(task);

    System.out.println(future.get()); // 30
} finally {
    executor.shutdown();
}
```

#### 3.4 Runnable vs Callable

| Feature            | Runnable                                     | Callable                       |
| ------------------ | -------------------------------------------- | ------------------------------ |
| Abstract method    | `run()`                                      | `call()`                       |
| Return value       | `void`                                       | Generic result                 |
| Checked exceptions | Cannot declare checked exceptions in `run()` | Can declare checked exceptions |
| Common execution   | `Thread`, `ExecutorService`                  | `ExecutorService`              |
| Result retrieval   | No direct result                             | Usually through `Future`       |

#### 3.5 Calling `run()` vs `start()`

This is a fundamental distinction.

```
Thread thread = new Thread(() ->
    System.out.println(Thread.currentThread().getName()));

thread.run();
```

Calling `run()` directly executes the method on the current thread. It does not create or start another thread.

Calling:

```
thread.start();
```

starts a new thread of execution, which eventually invokes `run()`.

A thread can be started only once.

```
Thread thread = new Thread(() ->
    System.out.println("Hello"));

thread.start();
thread.start(); // IllegalThreadStateException
```

A terminated thread cannot be restarted.

***

### 4. Thread Lifecycle

Java exposes thread states through the `Thread.State` enum.

The states are:

| State           | Meaning                                          |
| --------------- | ------------------------------------------------ |
| `NEW`           | Thread created but not started                   |
| `RUNNABLE`      | Thread is executing or eligible to execute       |
| `BLOCKED`       | Waiting to acquire an intrinsic monitor lock     |
| `WAITING`       | Waiting indefinitely for another thread's action |
| `TIMED_WAITING` | Waiting for a specified period                   |
| `TERMINATED`    | Execution has completed                          |

#### 4.1 NEW

```
Thread thread = new Thread(() ->
    System.out.println("Hello"));

System.out.println(thread.getState()); // NEW
```

The thread has been created but not started.

#### 4.2 RUNNABLE

After `start()`:

```
thread.start();
```

The thread enters the `RUNNABLE` state.

Java does not expose a separate `RUNNING` state through `Thread.State`.

A runnable thread may be executing or waiting for processor time.

#### 4.3 BLOCKED

A thread enters `BLOCKED` when it is waiting to acquire an intrinsic monitor lock.

Example:

```
class Shared {
    synchronized void process() {
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

If one thread holds the monitor while another tries to enter `process()`, the second thread may become `BLOCKED`.

#### 4.4 WAITING

A thread enters `WAITING` when it waits indefinitely for another thread's action.

Examples include:

```
thread.join();
```

```
object.wait();
```

```
LockSupport.park();
```

#### 4.5 TIMED\_WAITING

A thread enters `TIMED_WAITING` when it waits for a specified duration.

Examples:

```
Thread.sleep(1000);
```

```
thread.join(1000);
```

```
object.wait(1000);
```

#### 4.6 TERMINATED

A thread reaches `TERMINATED` when its `run()` method completes or exits because of an uncaught exception.

A terminated thread cannot be restarted.

***

### 5. Important Thread Methods

#### 5.1 `sleep()`

`Thread.sleep()` pauses the current thread for a specified duration.

```
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}
```

Important characteristics:

* It is a static method.
* It pauses the current thread.
* It does not release monitors held by the current thread.
* It can throw `InterruptedException`.
* It places the thread in `TIMED_WAITING` while sleeping.

#### 5.2 `join()`

`join()` allows one thread to wait for another thread to terminate.

```
Thread worker = new Thread(() ->
    System.out.println("Worker completed"));

worker.start();

try {
    worker.join();
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}

System.out.println("Main completed");
```

The main thread waits until `worker` terminates.

A successful return from `join()` after the target thread terminates also establishes a happens-before relationship: actions in the terminated thread happen-before the successful return from the corresponding `join()`.

#### 5.3 `yield()`

`Thread.yield()` is a scheduling hint suggesting that the current thread is willing to yield processor time.

```
Thread.yield();
```

It does not guarantee that another thread will execute.

#### 5.4 `currentThread()`

Returns the currently executing thread.

```
System.out.println(Thread.currentThread().getName());
```

#### 5.5 `isAlive()`

Returns true if a thread has been started and has not yet terminated.

```
Thread thread = new Thread(() -> {});

System.out.println(thread.isAlive()); // false

thread.start();
```

The exact result after `start()` depends on whether the thread has already completed.

#### 5.6 Thread Naming

```
Thread thread = new Thread(() -> {
    System.out.println(Thread.currentThread().getName());
});

thread.setName("worker-1");
thread.start();
```

Thread names are useful for logging and debugging.

***

### 6. Thread Priorities

Java defines priorities using:

* `Thread.MIN_PRIORITY`
* `Thread.NORM_PRIORITY`
* `Thread.MAX_PRIORITY`

Their standard values are:

| Constant        | Value |
| --------------- | ----- |
| `MIN_PRIORITY`  | 1     |
| `NORM_PRIORITY` | 5     |
| `MAX_PRIORITY`  | 10    |

Example:

```
Thread thread = new Thread(() ->
    System.out.println("Working"));

thread.setPriority(Thread.MAX_PRIORITY);
thread.start();
```

Thread priority is a scheduling hint.

It does not guarantee execution order, immediate execution or that a higher-priority thread always runs before a lower-priority thread.

***

### 7. Daemon Threads

A daemon thread is a background thread that does not prevent the JVM from shutting down.

Example:

```
Thread thread = new Thread(() -> {
    while (true) {
        System.out.println("Background task");
    }
});

thread.setDaemon(true);
thread.start();
```

The JVM may exit when only daemon threads remain.

Important points:

* `setDaemon(true)` must be called before the thread is started.
* Changing daemon status after a thread has started throws `IllegalThreadStateException`.
* Daemon threads should not be relied upon for essential cleanup or guaranteed completion.
* The JVM does not wait for daemon threads to finish before exiting.

***

### 8. Synchronization and Race Conditions

A race condition occurs when the result of a program depends on the timing or interleaving of concurrent operations.

Consider:

```
class Counter {
    int count = 0;

    void increment() {
        count++;
    }
}
```

The statement:

```
count++;
```

is not an atomic operation.

It involves reading, modifying and writing the value.

If multiple threads execute it concurrently, updates can be lost.

#### 8.1 Synchronizing a Method

Use the `synchronized` keyword to protect a critical section.

```
class Counter {
    private int count = 0;

    synchronized void increment() {
        count++;
    }

    synchronized int getCount() {
        return count;
    }
}
```

Only one thread at a time can execute a synchronized instance method while holding the same object's monitor.

#### 8.2 Synchronized Blocks

A synchronized block allows a smaller critical section.

```
class Counter {
    private int count = 0;

    void increment() {
        synchronized (this) {
            count++;
        }
    }
}
```

This locks the monitor associated with the current object.

#### 8.3 Instance Synchronization vs Static Synchronization

An instance synchronized method locks the current object.

```
synchronized void process() {
}
```

Equivalent monitor concept:

```
void process() {
    synchronized (this) {
        // critical section
    }
}
```

A static synchronized method locks the `Class` object associated with the declaring class.

```
static synchronized void process() {
}
```

Equivalent monitor concept:

```
static void process() {
    synchronized (Example.class) {
        // critical section
    }
}
```

Instance synchronization and static synchronization use different monitors.

Two synchronized instance methods on the same object compete for the same monitor.

Two synchronized static methods declared by the same class compete for that class's monitor.

#### 8.4 Synchronization and Different Objects

Consider:

```
Counter first = new Counter();
Counter second = new Counter();
```

Two threads can execute synchronized instance methods on `first` and `second` simultaneously because they use different monitors.

Synchronization is associated with an object monitor, not automatically with the class definition.

#### 8.5 Reentrant Synchronization

Java intrinsic locks are reentrant.

A thread that already owns an object's monitor can acquire the same monitor again.

```
class Example {
    synchronized void first() {
        second();
    }

    synchronized void second() {
        System.out.println("Second");
    }
}
```

This does not deadlock merely because `first()` calls `second()`.

The same thread already owns the monitor and can re-enter it.

***

### 9. Inter-Thread Communication

Java provides `wait()`, `notify()` and `notifyAll()` for communication between threads using an object's monitor.

These methods are defined by `Object`.

#### 9.1 `wait()`

A thread calling `wait()` on an object:

* Must own that object's monitor.
* Releases that object's monitor.
* Enters a waiting state.
* Waits until notified, interrupted or otherwise released according to the method's contract.

Example:

```
synchronized (lock) {
    lock.wait();
}
```

Calling `wait()` without owning the monitor throws `IllegalMonitorStateException`.

#### 9.2 `notify()`

Wakes one thread waiting on the object's monitor.

```
synchronized (lock) {
    lock.notify();
}
```

The notified thread cannot continue inside the synchronized region until it reacquires the monitor.

#### 9.3 `notifyAll()`

Wakes all threads waiting on the object's monitor.

```
synchronized (lock) {
    lock.notifyAll();
}
```

The awakened threads compete to reacquire the monitor.

#### 9.4 Correct Wait Pattern

Use a loop to check the condition:

```
synchronized (lock) {
    while (!condition) {
        lock.wait();
    }

    // Continue when the condition is satisfied.
}
```

Why use `while` rather than `if`?

* A thread can wake up without the condition becoming true.
* Another thread may consume or change the condition before the awakened thread reacquires the lock.
* Spurious wakeups are permitted.

The condition must be checked again after waking.

#### 9.5 `wait()` vs `sleep()`

| Feature                    | `wait()`                                         | `sleep()`            |
| -------------------------- | ------------------------------------------------ | -------------------- |
| Declared in                | `Object`                                         | `Thread`             |
| Static or instance         | Instance                                         | Static               |
| Requires monitor ownership | Yes                                              | No                   |
| Releases monitor           | Yes, the monitor of the object on which it waits | No                   |
| Purpose                    | Inter-thread coordination                        | Pause current thread |
| Can be interrupted         | Yes                                              | Yes                  |

A common mistake is assuming `sleep()` releases a synchronized lock. It does not.

***

### 10. Java Memory Model

The Java Memory Model (JMM) defines how threads interact through memory and which visibility and ordering guarantees the language provides.

Without proper synchronization, one thread may not immediately observe changes made by another thread.

#### 10.1 Visibility Problem

Consider:

```
class Shared {
    boolean running = true;

    void stop() {
        running = false;
    }
}
```

One thread may repeatedly read `running` while another thread changes it.

Without a suitable synchronization mechanism, the reading thread is not guaranteed to observe the update promptly.

#### 10.2 `volatile`

The `volatile` keyword provides visibility and ordering guarantees for a variable.

```
class Shared {
    volatile boolean running = true;

    void stop() {
        running = false;
    }
}
```

A write to a volatile variable happens-before a subsequent read of that variable.

Volatile also establishes ordering constraints around volatile accesses.

However, `volatile` does not make compound operations atomic.

This remains unsafe:

```
volatile int count = 0;

void increment() {
    count++;
}
```

Multiple threads can still lose updates.

Use synchronization or an atomic counter for compound updates.

#### 10.3 Atomicity vs Visibility

These are different concepts.

* **Atomicity:** An operation appears indivisible.
* **Visibility:** Changes made by one thread become observable by another.
* **Ordering:** Operations are observed in an order consistent with the relevant memory-model guarantees.

A variable being volatile provides visibility and ordering guarantees, but does not make every operation involving it atomic.

#### 10.4 Happens-Before Relationship

Happens-before is a key Java Memory Model concept.

If action A happens-before action B, the effects of A are visible to B under the memory-model rules.

Important happens-before relationships include:

| Relationship            | Guarantee                                                                            |
| ----------------------- | ------------------------------------------------------------------------------------ |
| Program order           | Earlier actions in a thread happen-before later actions in that thread               |
| Monitor unlock/lock     | Unlocking a monitor happens-before a subsequent lock of the same monitor             |
| Volatile write/read     | A volatile write happens-before a subsequent read of the same variable               |
| Thread start            | Calling `start()` happens-before actions in the started thread                       |
| Thread termination/join | Thread actions happen-before another thread successfully returns from `join()` on it |
| Transitivity            | If A happens-before B and B happens-before C, A happens-before C                     |

These guarantees are essential when determining whether a concurrent program is correct.

***

### 11. Explicit Locking

Java provides explicit locking through the `java.util.concurrent.locks` package.

The main interface is `Lock`.

#### 11.1 ReentrantLock

`ReentrantLock` provides explicit lock and unlock operations.

```
class Counter {
    private int count = 0;

    private final ReentrantLock lock = new ReentrantLock();

    void increment() {
        lock.lock();

        try {
            count++;
        } finally {
            lock.unlock();
        }
    }
}
```

Always release the lock in a `finally` block to avoid leaving it locked if an exception occurs.

#### 11.2 ReentrantLock vs synchronized

| Feature                   | `synchronized`                   | `ReentrantLock`              |
| ------------------------- | -------------------------------- | ---------------------------- |
| Lock management           | Automatic                        | Explicit                     |
| Release                   | Automatically when monitor exits | Must call `unlock()`         |
| Reentrant                 | Yes                              | Yes                          |
| Timed acquisition         | No direct equivalent             | `tryLock(timeout, unit)`     |
| Non-blocking attempt      | No direct equivalent             | `tryLock()`                  |
| Interruptible acquisition | No direct equivalent             | `lockInterruptibly()`        |
| Multiple conditions       | One monitor wait set             | Multiple `Condition` objects |

Use `synchronized` when intrinsic monitor locking is sufficient.

Use `ReentrantLock` when explicit lock-management capabilities are needed.

#### 11.3 `tryLock()`

Attempts to acquire a lock without waiting indefinitely.

```
if (lock.tryLock()) {
    try {
        System.out.println("Lock acquired");
    } finally {
        lock.unlock();
    }
} else {
    System.out.println("Could not acquire lock");
}
```

A timed variant is also available:

```
boolean acquired = lock.tryLock(1, TimeUnit.SECONDS);
```

The timed form can throw `InterruptedException`.

#### 11.4 Conditions

A `Condition` allows threads to wait for and signal conditions associated with a `Lock`.

```
Lock lock = new ReentrantLock();
Condition condition = lock.newCondition();
```

Waiting:

```
lock.lock();

try {
    while (!ready) {
        condition.await();
    }
} finally {
    lock.unlock();
}
```

Signalling:

```
lock.lock();

try {
    ready = true;
    condition.signalAll();
} finally {
    lock.unlock();
}
```

Like monitor-based waiting, conditions should generally be used with a loop that rechecks the condition.

***

### 12. Atomic Variables

The `java.util.concurrent.atomic` package provides classes that support atomic operations on individual variables.

Examples include:

* `AtomicInteger`
* `AtomicLong`
* `AtomicBoolean`
* `AtomicReference`
* `AtomicIntegerArray`
* `AtomicLongArray`
* `LongAdder`
* `LongAccumulator`

#### 12.1 AtomicInteger

```
AtomicInteger counter = new AtomicInteger(0);

counter.incrementAndGet();

System.out.println(counter.get()); // 1
```

Important methods:

| Method              | Purpose                                                      |
| ------------------- | ------------------------------------------------------------ |
| `get()`             | Reads the current value                                      |
| `set()`             | Sets a value                                                 |
| `incrementAndGet()` | Increments and returns the new value                         |
| `getAndIncrement()` | Returns the old value, then increments                       |
| `decrementAndGet()` | Decrements and returns the new value                         |
| `addAndGet()`       | Adds a value and returns the new value                       |
| `compareAndSet()`   | Updates only if the current value matches the expected value |
| `getAndSet()`       | Replaces the value and returns the previous value            |

#### 12.2 Compare-and-Set

Compare-and-set (CAS) updates a value only when it matches an expected value.

```
AtomicInteger value = new AtomicInteger(10);

boolean updated = value.compareAndSet(10, 20);

System.out.println(updated);     // true
System.out.println(value.get()); // 20
```

If the current value does not match the expected value, the update fails.

CAS is a fundamental building block for many non-blocking concurrent algorithms.

#### 12.3 LongAdder

`LongAdder` is useful for high-contention statistical counters.

```
LongAdder counter = new LongAdder();

counter.increment();
counter.add(5);

System.out.println(counter.sum());
```

Unlike a simple `AtomicLong`, `LongAdder` can distribute updates across internal cells to reduce contention.

Its `sum()` method is not an atomic snapshot with respect to concurrent updates.

Use it for high-throughput statistics rather than situations requiring a single linearizable counter value at every instant.

***

### 13. ThreadLocal

`ThreadLocal<T>` provides a separate value for each thread.

Example:

```
ThreadLocal<String> context =
    ThreadLocal.withInitial(() -> "Default");

Runnable task = () -> {
    context.set(Thread.currentThread().getName());
    System.out.println(context.get());
};

new Thread(task).start();
new Thread(task).start();
```

Each thread has its own independently stored value.

Common use cases include:

* Per-thread context.
* Legacy APIs requiring thread-specific state.
* Temporary request context in certain execution models.

#### 13.1 Removing ThreadLocal Values

```
context.remove();
```

This removes the current thread's value.

This is particularly important when using thread pools, because worker threads are reused.

Without cleanup, a later task may observe stale values associated with the previous task.

#### 13.2 ThreadLocal and Virtual Threads

Virtual threads support `ThreadLocal`, but using large numbers of thread-local values can increase memory usage when creating many virtual threads.

Scoped Values provide an alternative for certain cases where context needs to be shared down a call chain without mutable thread-local state.

Scoped Values are a finalized Java 25 feature; see the existing Java 25 feature guide for their dedicated coverage.

***

### 14. Executor Framework

Creating a new platform thread for every task can be inefficient.

The `Executor` framework separates task submission from the mechanics of executing tasks.

Important interfaces include:

* `Executor`
* `ExecutorService`
* `ScheduledExecutorService`
* `ScheduledFuture`

#### 14.1 Executor

The basic `Executor` interface has one method:

```
void execute(Runnable command);
```

Example:

```
Executor executor = command -> new Thread(command).start();

executor.execute(() ->
    System.out.println("Executing task"));
```

An executor determines how submitted tasks are executed.

#### 14.2 ExecutorService

`ExecutorService` provides lifecycle management, task submission and result retrieval.

Example:

```
ExecutorService executor =
    Executors.newFixedThreadPool(2);

try {
    executor.submit(() ->
        System.out.println("Task 1"));

    executor.submit(() ->
        System.out.println("Task 2"));
} finally {
    executor.shutdown();
}
```

#### 14.3 Common Executor Factories

| Factory                     | Behavior                                                                            |
| --------------------------- | ----------------------------------------------------------------------------------- |
| `newSingleThreadExecutor()` | Uses one worker thread                                                              |
| `newFixedThreadPool(n)`     | Uses a fixed number of worker threads                                               |
| `newCachedThreadPool()`     | Reuses previously constructed threads where possible and creates new ones as needed |
| `newScheduledThreadPool(n)` | Supports delayed and periodic task execution                                        |
| `newWorkStealingPool()`     | Uses a work-stealing pool, commonly based on ForkJoinPool                           |

The factory methods are convenient, but production systems should consider thread limits, queue capacity, task rejection and resource management.

#### 14.4 Submitting Tasks

Using `execute()`:

```
executor.execute(() ->
    System.out.println("Task"));
```

Using `submit()`:

```
Future<?> future = executor.submit(() ->
    System.out.println("Task"));
```

Important difference:

* `execute()` accepts a `Runnable` and does not return a result handle.
* `submit()` returns a `Future` representing the submitted task.

Exceptions from tasks submitted using `submit()` are captured by the returned `Future` and can be observed through `get()`.

#### 14.5 Shutting Down an Executor

`shutdown()`:

* Stops accepting new tasks.
* Allows previously submitted tasks to complete.

`shutdownNow()`:

* Attempts to stop currently executing tasks.
* Returns tasks that were awaiting execution.
* Typically interrupts worker threads.

Neither method guarantees that every task will terminate immediately.

Example:

```
executor.shutdown();

try {
    if (!executor.awaitTermination(10, TimeUnit.SECONDS)) {
        executor.shutdownNow();
    }
} catch (InterruptedException e) {
    executor.shutdownNow();
    Thread.currentThread().interrupt();
}
```

In Java 19 and later, `ExecutorService` extends `AutoCloseable`, so it can also be managed with try-with-resources.

```
try (ExecutorService executor =
         Executors.newFixedThreadPool(2)) {

    executor.submit(() ->
        System.out.println("Task"));
}
```

Closing an executor initiates orderly shutdown and waits for submitted tasks to finish.

***

### 15. ScheduledExecutorService

`ScheduledExecutorService` supports delayed and periodic execution.

#### 15.1 Delayed Execution

```
ScheduledExecutorService scheduler =
    Executors.newScheduledThreadPool(1);

scheduler.schedule(
    () -> System.out.println("Executed later"),
    5,
    TimeUnit.SECONDS
);
```

#### 15.2 Fixed-Rate Execution

```
scheduler.scheduleAtFixedRate(
    () -> System.out.println("Task"),
    0,
    5,
    TimeUnit.SECONDS
);
```

The next execution is scheduled according to the fixed-rate schedule.

If one execution takes longer than the period, subsequent executions may start late, but executions of the same periodic task do not overlap.

#### 15.3 Fixed-Delay Execution

```
scheduler.scheduleWithFixedDelay(
    () -> System.out.println("Task"),
    0,
    5,
    TimeUnit.SECONDS
);
```

The delay is measured from the termination of one execution to the start of the next.

#### 15.4 Fixed Rate vs Fixed Delay

| Feature                            | Fixed Rate                    | Fixed Delay                                                    |
| ---------------------------------- | ----------------------------- | -------------------------------------------------------------- |
| Scheduling basis                   | Target start-time schedule    | Delay after previous completion                                |
| Long-running task                  | Next execution may start late | Next execution waits for the configured delay after completion |
| Same periodic task overlaps itself | No                            | No                                                             |

An exception thrown by a periodic task suppresses subsequent executions of that periodic task.

***

### 16. Future and FutureTask

`Future<V>` represents the result of an asynchronous computation.

Important methods:

| Method               | Purpose                               |
| -------------------- | ------------------------------------- |
| `get()`              | Waits for and retrieves the result    |
| `get(timeout, unit)` | Waits up to a specified duration      |
| `isDone()`           | Checks whether the task completed     |
| `isCancelled()`      | Checks whether the task was cancelled |
| `cancel(boolean)`    | Attempts to cancel the task           |

Example:

```
ExecutorService executor =
    Executors.newSingleThreadExecutor();

try {
    Future<Integer> future =
        executor.submit(() -> 100);

    System.out.println(future.get()); // 100
} finally {
    executor.shutdown();
}
```

`get()` blocks until the result is available, the task is cancelled, or an exception occurs.

It can throw:

* `InterruptedException`
* `ExecutionException`
* `CancellationException` in relevant cancellation cases

#### 16.1 FutureTask

`FutureTask<V>` implements both `Runnable` and `Future<V>`.

```
FutureTask<Integer> task =
    new FutureTask<>(() -> 10 + 20);

new Thread(task).start();

try {
    System.out.println(task.get()); // 30
} catch (InterruptedException | ExecutionException e) {
    e.printStackTrace();
}
```

A `FutureTask` can be executed by a thread or submitted to an executor.

***

### 17. CompletableFuture

`CompletableFuture<T>` represents a future result that can be explicitly completed and composed with other asynchronous operations.

It implements both `Future<T>` and `CompletionStage<T>`.

#### 17.1 Creating an Asynchronous Task

```
CompletableFuture<Void> future =
    CompletableFuture.runAsync(() ->
        System.out.println("Async task"));
```

`runAsync()` executes a task without returning a result.

For a result:

```
CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> 100);
```

`supplyAsync()` returns a result.

When no executor is specified, these asynchronous operations generally use the common ForkJoinPool.

#### 17.2 `thenApply()`

Transforms the result of a completed stage.

```
CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> 10)
        .thenApply(value -> value * 2);
```

The result is 20.

#### 17.3 `thenAccept()`

Consumes the result without returning another value.

```
CompletableFuture<Void> future =
    CompletableFuture.supplyAsync(() -> "Java")
        .thenAccept(System.out::println);
```

#### 17.4 `thenRun()`

Runs an action after the previous stage completes, without receiving its result.

```
CompletableFuture<Void> future =
    CompletableFuture.supplyAsync(() -> "Java")
        .thenRun(() -> System.out.println("Completed"));
```

#### 17.5 Synchronous vs Asynchronous Continuations

Examples:

* `thenApply()`
* `thenApplyAsync()`

A non-async continuation may execute in the thread that completes the previous stage or another thread that invokes the continuation, depending on the completion circumstances.

An async continuation is submitted for asynchronous execution, using the default asynchronous execution facility or a supplied executor.

Example with an explicit executor:

```
ExecutorService executor =
    Executors.newFixedThreadPool(2);

CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> 10, executor)
        .thenApplyAsync(value -> value * 2, executor);
```

#### 17.6 Combining Futures

`thenCombine()` combines results from two independent stages.

```
CompletableFuture<Integer> first =
    CompletableFuture.supplyAsync(() -> 10);

CompletableFuture<Integer> second =
    CompletableFuture.supplyAsync(() -> 20);

CompletableFuture<Integer> result =
    first.thenCombine(second, Integer::sum);
```

Result:

```
30
```

#### 17.7 Composing Futures

Use `thenCompose()` when the next operation itself returns a `CompletionStage`.

```
CompletableFuture<String> result =
    CompletableFuture.supplyAsync(() -> "user-1")
        .thenCompose(id ->
            CompletableFuture.supplyAsync(() ->
                "Profile: " + id));
```

Difference:

* `thenApply()` transforms a value.
* `thenCompose()` flattens a nested asynchronous result.

#### 17.8 Handling Exceptions

`exceptionally()` provides a fallback result when a stage completes exceptionally.

```
CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> {
        throw new RuntimeException("Failure");
    }).exceptionally(exception -> 0);
```

`handle()` processes both successful and exceptional completion.

```
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "Java")
        .handle((result, exception) -> {
            if (exception != null) {
                return "Failed";
            }

            return result;
        });
```

`whenComplete()` observes completion but normally preserves the original result or exception unless the callback itself fails.

#### 17.9 Waiting for Multiple Futures

`allOf()` returns a future that completes when all supplied futures complete.

```
CompletableFuture<Void> all =
    CompletableFuture.allOf(first, second);
```

`anyOf()` returns a future that completes when any supplied future completes.

```
CompletableFuture<Object> any =
    CompletableFuture.anyOf(first, second);
```

`anyOf()` does not mean that all remaining tasks are cancelled automatically.

***

### 18. Fork/Join Framework

The Fork/Join framework is designed for tasks that can be divided into smaller subtasks and combined.

Important classes include:

* `ForkJoinPool`
* `ForkJoinTask`
* `RecursiveTask<V>`
* `RecursiveAction`

#### 18.1 RecursiveTask

`RecursiveTask<V>` represents a task that returns a result.

Example:

```
class SumTask extends RecursiveTask<Integer> {
    private final int[] numbers;
    private final int start;
    private final int end;

    SumTask(int[] numbers, int start, int end) {
        this.numbers = numbers;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Integer compute() {
        if (end - start <= 2) {
            int sum = 0;

            for (int i = start; i < end; i++) {
                sum += numbers[i];
            }

            return sum;
        }

        int middle = (start + end) / 2;

        SumTask left =
            new SumTask(numbers, start, middle);

        SumTask right =
            new SumTask(numbers, middle, end);

        left.fork();

        int rightResult = right.compute();
        int leftResult = left.join();

        return leftResult + rightResult;
    }
}
```

Execute:

```
ForkJoinPool pool = new ForkJoinPool();

try {
    int[] numbers = {1, 2, 3, 4, 5, 6};

    int result = pool.invoke(
        new SumTask(numbers, 0, numbers.length));

    System.out.println(result); // 21
} finally {
    pool.shutdown();
}
```

#### 18.2 RecursiveAction

`RecursiveAction` represents a task that does not return a result.

It is useful for parallel operations that perform actions rather than calculate a returned value.

#### 18.3 Work Stealing

Fork/Join pools use work-stealing techniques.

When a worker has no local work, it may steal tasks from another worker's queue.

This helps distribute work dynamically.

Fork/Join is especially suitable for CPU-intensive divide-and-conquer tasks.

It is not automatically the best choice for blocking I/O operations.

***

### 19. Concurrent Collections

The `java.util.concurrent` package provides collections designed for concurrent access.

#### 19.1 ConcurrentHashMap

`ConcurrentHashMap` supports concurrent retrievals and updates.

```
ConcurrentHashMap<String, Integer> map =
    new ConcurrentHashMap<>();

map.put("Java", 25);
map.put("Spring", 20);
```

Important characteristics:

* Does not allow null keys or values.
* Supports concurrent operations.
* Provides atomic operations such as `putIfAbsent()` and `computeIfAbsent()`.
* Does not guarantee iteration order.
* Iterators are weakly consistent rather than fail-fast.

Example:

```
map.putIfAbsent("Java", 30);
```

The value is inserted only if the key is absent.

#### 19.2 CopyOnWriteArrayList

`CopyOnWriteArrayList` creates a new underlying array for mutation operations.

```
CopyOnWriteArrayList<String> list =
    new CopyOnWriteArrayList<>();

list.add("Java");
list.add("Spring");
```

Characteristics:

* Suitable for read-heavy workloads.
* Iterators use a snapshot of the array at iterator creation.
* Iterator operations do not reflect later modifications.
* Iterator mutation methods are unsupported.
* Writes can be expensive because they copy the underlying array.

#### 19.3 BlockingQueue

`BlockingQueue` supports producer-consumer coordination.

Important implementations include:

* `ArrayBlockingQueue`
* `LinkedBlockingQueue`
* `PriorityBlockingQueue`
* `DelayQueue`
* `SynchronousQueue`

Example:

```
BlockingQueue<String> queue =
    new ArrayBlockingQueue<>(10);
```

A producer:

```
queue.put("Task");
```

A consumer:

```
String task = queue.take();
```

`put()` waits if the queue is full.

`take()` waits if the queue is empty.

#### 19.4 Concurrent Collections Comparison

| Collection              | Important characteristic                 |
| ----------------------- | ---------------------------------------- |
| `ConcurrentHashMap`     | Concurrent key-value access              |
| `CopyOnWriteArrayList`  | Snapshot iteration; read-heavy use cases |
| `ArrayBlockingQueue`    | Bounded array-backed blocking queue      |
| `LinkedBlockingQueue`   | Optionally bounded linked queue          |
| `PriorityBlockingQueue` | Priority-based blocking retrieval        |
| `SynchronousQueue`      | Direct handoff without storing elements  |

***

### 20. Deadlock, Livelock and Starvation

#### 20.1 Deadlock

Deadlock occurs when threads wait indefinitely for resources held by each other.

Example:

```
Object lockA = new Object();
Object lockB = new Object();

Thread first = new Thread(() -> {
    synchronized (lockA) {
        synchronized (lockB) {
            System.out.println("First");
        }
    }
});

Thread second = new Thread(() -> {
    synchronized (lockB) {
        synchronized (lockA) {
            System.out.println("Second");
        }
    }
});
```

If each thread acquires one lock and waits for the other, deadlock can occur.

A common prevention strategy is to acquire locks in a consistent global order.

#### 20.2 Livelock

Livelock occurs when threads remain active but continuously react to each other without making useful progress.

Unlike deadlock, threads are not necessarily blocked.

#### 20.3 Starvation

Starvation occurs when a thread is repeatedly denied access to resources or CPU time and cannot make sufficient progress.

Possible causes include:

* Unfair lock acquisition.
* Excessive priority differences.
* Long-running critical sections.
* Resource contention.

#### 20.4 Comparison

| Problem    | Thread behavior                                         |
| ---------- | ------------------------------------------------------- |
| Deadlock   | Threads are blocked waiting for resources               |
| Livelock   | Threads remain active but make no progress              |
| Starvation | A thread cannot obtain sufficient resources to progress |

***

### 21. Thread Interruption

Interruption is Java's cooperative mechanism for requesting that a thread stop or cancel its current work.

It does not forcibly terminate a thread.

#### 21.1 Interrupting a Thread

```
Thread worker = new Thread(() -> {
    while (!Thread.currentThread().isInterrupted()) {
        // Perform work
    }
});

worker.start();
worker.interrupt();
```

The worker checks its interrupt status and exits when interruption is requested.

#### 21.2 `isInterrupted()`

Checks the interrupt status of a specified thread without clearing it.

```
boolean interrupted = worker.isInterrupted();
```

#### 21.3 `Thread.interrupted()`

Checks the interrupt status of the current thread and clears it.

```
boolean interrupted = Thread.interrupted();
```

This distinction is important:

| Method                 | Checks which thread? | Clears interrupt status? |
| ---------------------- | -------------------- | ------------------------ |
| `isInterrupted()`      | Specified thread     | No                       |
| `Thread.interrupted()` | Current thread       | Yes                      |

#### 21.4 InterruptedException

Methods such as `sleep()`, `wait()` and `join()` can throw `InterruptedException`.

When such a method throws this exception, the interrupt status is cleared as part of the operation.

If a method cannot propagate `InterruptedException`, it may restore the interrupt status:

```
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    return;
}
```

Do not silently swallow interruption unless the application has a deliberate reason to do so.

***

### 22. Virtual Threads

Virtual threads were finalized in Java 21.

They are lightweight threads managed by the Java runtime rather than being permanently mapped one-to-one to operating-system threads.

They allow applications to create large numbers of concurrent tasks without requiring an equally large number of platform threads.

#### 22.1 Creating a Virtual Thread

Using the `Thread` API:

```
Thread thread = Thread.startVirtualThread(() -> {
    System.out.println("Running in virtual thread");
});
```

Using a builder:

```
Thread thread = Thread.ofVirtual()
    .name("virtual-worker")
    .start(() -> System.out.println("Hello"));
```

#### 22.2 Virtual Thread Executor

Java provides an executor factory:

```
try (ExecutorService executor =
         Executors.newVirtualThreadPerTaskExecutor()) {

    executor.submit(() ->
        System.out.println("Task 1"));

    executor.submit(() ->
        System.out.println("Task 2"));
}
```

The executor creates a new virtual thread for each submitted task.

The executor's lifecycle should still be managed correctly.

#### 22.3 Platform Threads vs Virtual Threads

| Feature       | Platform Thread                    | Virtual Thread                                       |
| ------------- | ---------------------------------- | ---------------------------------------------------- |
| Execution     | OS-managed thread                  | JVM-managed lightweight thread                       |
| Resource cost | Generally higher                   | Generally lower                                      |
| Typical use   | General-purpose tasks and CPU work | Large numbers of concurrent blocking tasks           |
| Scheduling    | OS scheduler                       | JVM schedules virtual threads onto carrier threads   |
| Stack         | Conventional platform-thread stack | Managed stack representation that can grow as needed |

#### 22.4 Carrier Threads

A virtual thread executes by being mounted on a platform thread, called a carrier thread.

When a virtual thread blocks in a supported operation, it can often be unmounted, allowing the carrier thread to execute another virtual thread.

The runtime manages mounting and unmounting.

#### 22.5 Virtual Threads Are Not Faster CPU Threads

Virtual threads are primarily designed to improve scalability for workloads with many concurrent tasks, especially tasks that spend significant time waiting.

They do not make CPU-intensive work execute faster by themselves.

For CPU-bound workloads, the number of concurrently executing tasks should generally be related to available processor capacity.

#### 22.6 Thread Pinning

Certain operations can prevent a virtual thread from unmounting from its carrier thread.

This is known as pinning.

Historically, blocking while inside a `synchronized` region could pin a virtual thread.

Java 24 improved this behavior through JEP 491, allowing virtual threads to unmount from carrier threads while blocked in synchronized methods or statements in the relevant circumstances.

Native or foreign-function interactions can still have pinning considerations.

Refer to the existing Java 25 feature guide for the dedicated discussion of virtual-thread behavior and pinning.

#### 22.7 ThreadLocal and Virtual Threads

Virtual threads support thread-local variables.

However, creating many virtual threads, each with substantial thread-local state, can consume significant memory.

Use thread-local state deliberately.

Scoped Values provide a useful alternative for certain immutable context-propagation scenarios.

***

### 23. Structured Concurrency

Structured concurrency treats related concurrent tasks as a single unit of work with a defined lifetime and ownership relationship.

It aims to make concurrent task management easier to understand and control.

The key ideas include:

* A parent task starts child tasks.
* The parent waits for or manages child completion.
* Failure and cancellation can be coordinated.
* The lifetime of child tasks is constrained by the parent task's scope.

Structured concurrency is a preview feature in Java 25.

The Java 25 API uses `StructuredTaskScope` under the `java.util.concurrent` package, subject to preview-feature compilation and runtime requirements.

Example of the general API shape:

```
// Preview API: compile and run with --enable-preview
try (var scope = StructuredTaskScope.open()) {
    var first = scope.fork(() -> "First");
    var second = scope.fork(() -> "Second");

    scope.join();

    System.out.println(first.get());
    System.out.println(second.get());
}
```

The exact task-scope policy and result handling depend on the selected API and policy configuration.

Structured concurrency is not a replacement for every executor or asynchronous API. It addresses the lifecycle and coordination of related concurrent tasks.

Refer to the existing Java 25 feature guide for its dedicated coverage.

***

### 24. Common Certification Traps

1. **`start()` vs `run()`:** `start()` initiates a new thread; direct `run()` invocation executes on the current thread.
2. **Thread reuse:** A terminated thread cannot be restarted.
3. **Thread states:** Java exposes `RUNNABLE`, not separate `RUNNING` and `READY` states.
4. **`sleep()`:** Pauses the current thread and does not release intrinsic locks.
5. **`wait()`:** Requires monitor ownership and releases the monitor on which it waits.
6. **`notify()`:** Wakes one waiting thread, but does not immediately transfer monitor ownership.
7. **`notifyAll()`:** Wakes all waiting threads, which must compete to reacquire the monitor.
8. **Wait conditions:** Use a `while` loop to recheck conditions after waking.
9. **Synchronization:** Instance synchronized methods lock the instance; static synchronized methods lock the class object.
10. **Different objects:** Synchronized methods on different instances do not automatically block one another.
11. **Reentrancy:** Java intrinsic locks and `ReentrantLock` are reentrant.
12. **Volatile:** Provides visibility and ordering guarantees, not atomicity for compound operations.
13. **Increment operations:** `count++` is not atomic, even when `count` is volatile.
14. **Happens-before:** Thread start, monitor unlock/lock, volatile write/read and successful join establish important ordering relationships.
15. **Interruption:** `interrupt()` requests cooperation; it does not forcibly kill a thread.
16. **Interrupt status:** `Thread.interrupted()` clears the current thread's status; `isInterrupted()` does not.
17. **Callable:** Can return a value and declare checked exceptions; `Runnable` cannot return a result.
18. **Future:** `get()` blocks until the result is available or the task completes exceptionally or is cancelled.
19. **Executor shutdown:** `shutdown()` does not immediately terminate already submitted tasks.
20. **Periodic tasks:** An uncaught exception from a periodic task suppresses subsequent executions of that task.
21. **Fixed rate vs fixed delay:** Fixed rate uses a target schedule; fixed delay measures the delay after completion.
22. **CompletableFuture:** `thenApply()` transforms a value; `thenCompose()` flattens an asynchronous result.
23. **Async continuations:** Non-async and async continuation methods have different execution-placement guarantees.
24. **ConcurrentHashMap:** Does not permit null keys or values.
25. **CopyOnWriteArrayList:** Iterators use a snapshot and do not reflect later modifications.
26. **BlockingQueue:** `put()` waits when full; `take()` waits when empty.
27. **Fork/Join:** Uses task decomposition and work stealing; it is not automatically suitable for blocking I/O.
28. **Deadlock:** Can occur when threads acquire locks in inconsistent orders.
29. **Daemon threads:** Do not prevent JVM shutdown; they should not be used for guaranteed cleanup.
30. **Virtual threads:** Improve concurrency scalability, not CPU-bound execution speed.
31. **Virtual thread pinning:** Understand the Java 24 improvement to synchronized blocking behavior.
32. **Structured concurrency:** A Java 25 preview feature; preview APIs require appropriate compilation and runtime flags.

***

### 25. Practical Development Considerations

When implementing concurrent Java applications:

* Prefer `Runnable` or `Callable` to separate tasks from thread management.
* Use executors instead of creating unmanaged platform threads for every task.
* Protect shared mutable state using appropriate synchronization.
* Use atomic classes for simple concurrent counters and state updates.
* Use concurrent collections for shared concurrent data structures.
* Always release explicit locks in `finally` blocks.
* Preserve interruption status when interruption cannot be propagated.
* Avoid unnecessary locking and long-running critical sections.
* Establish a consistent lock acquisition order to reduce deadlock risk.
* Use virtual threads for large numbers of blocking tasks where appropriate.
* Do not assume virtual threads improve CPU-bound workloads.
* Use bounded resource management for workloads that can overwhelm downstream services.
* Measure concurrency behavior under realistic workloads.
* Avoid using parallel streams and asynchronous execution without considering resource contention.

For backend services, concurrency often involves request processing, database access, remote service calls, scheduled jobs and asynchronous event handling. The correct approach depends on the workload, resource limits and consistency requirements.

***

### 26. Official References

* [Java 25 Thread API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html)
* [Runnable API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Runnable.html)
* [Callable API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Callable.html)
* [ExecutorService API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ExecutorService.html)
* [CompletableFuture API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html)
* [Concurrent Collections](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/package-summary.html)
* [ReentrantLock API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html)
* [AtomicInteger API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html)
* [Virtual Threads](https://docs.oracle.com/en/java/javase/25/core/virtual-threads.html)
* [Java Language Specification – Threads and Locks](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html)
* [Java Virtual Machine Specification](https://docs.oracle.com/javase/specs/jvms/se25/html/index.html)

***

### 27. Study Checklist

* Explain processes, threads, concurrency and parallelism.
* Create threads using `Thread` and `Runnable`.
* Understand `Callable` and how it differs from `Runnable`.
* Distinguish `start()` from `run()`.
* Identify all six Java thread states.
* Understand `sleep()`, `join()`, `yield()` and `isAlive()`.
* Explain daemon threads and thread priorities.
* Identify race conditions and protect critical sections.
* Understand intrinsic locks and reentrant synchronization.
* Differentiate instance and static synchronization.
* Explain `wait()`, `notify()` and `notifyAll()`.
* Distinguish `wait()` from `sleep()`.
* Understand visibility, atomicity and ordering.
* Explain `volatile` and happens-before relationships.
* Use `ReentrantLock` and `Condition`.
* Use atomic variables and compare-and-set operations.
* Understand `ThreadLocal` and its cleanup.
* Create and manage `ExecutorService` instances.
* Distinguish `execute()` from `submit()`.
* Understand executor shutdown and task cancellation.
* Schedule delayed and periodic tasks.
* Use `Future`, `FutureTask` and `CompletableFuture`.
* Distinguish `thenApply()` from `thenCompose()`.
* Understand asynchronous continuation execution.
* Explain Fork/Join and work stealing.
* Identify suitable concurrent collections.
* Explain deadlock, livelock and starvation.
* Understand thread interruption and interrupt status.
* Explain virtual threads, carrier threads and pinning.
* Recognize Java 25 Structured Concurrency as a preview feature.

**Completion objective:** Be able to analyze concurrent Java code, identify thread states and synchronization behavior, determine whether shared data is safely accessed, understand asynchronous execution and select the appropriate concurrency API for a given task.
