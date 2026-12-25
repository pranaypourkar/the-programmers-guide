# Synchronize Virtual Threads Without Pinning

<table data-header-hidden><thead><tr><th width="197"></th><th></th></tr></thead><tbody><tr><td>Property</td><td>Details</td></tr><tr><td>JEP</td><td><a href="https://openjdk.org/jeps/491">JEP 491 – Synchronize Virtual Threads without Pinning</a></td></tr><tr><td>Introduced</td><td>Java 24</td></tr><tr><td>Status</td><td>Final</td></tr><tr><td>Category</td><td>JVM and Performance</td></tr><tr><td>Related technology</td><td>Project Loom, Virtual Threads, JVM Monitor Management</td></tr></tbody></table>

### 1. Overview

Java 24 introduced **Synchronize Virtual Threads without Pinning**, an enhancement that improves the scalability of applications using virtual threads and Java's `synchronized` construct.

Before Java 24, a virtual thread could become pinned to its carrier platform thread when it performed a blocking operation while executing inside a `synchronized` method or block.

When this happened, the carrier thread could not be released for other virtual threads while the operation was blocked.

This reduced the scalability benefits of virtual threads, particularly in applications performing blocking I/O while holding a monitor.

Java 24 changes the JVM's monitor implementation so that virtual threads can unmount from their carrier threads while holding Java monitors.

The main benefits are:

* Better scalability for virtual-thread-based applications.
* Reduced carrier-thread blocking.
* Ability to use `synchronized` without the previous monitor-related pinning concern.
* Less need to replace synchronized code with `ReentrantLock` purely to avoid pinning.

This is an internal JVM enhancement. Existing Java synchronization code continues to work without modification.

### 2. Problem Statement

#### 2.1 Understanding Virtual Threads

Virtual threads are lightweight threads managed by the Java runtime rather than being directly mapped one-to-one to operating-system threads.

A virtual thread executes on a platform thread called a **carrier thread**.

When a virtual thread performs a blocking operation that supports unmounting, the JVM can suspend that virtual thread and release its carrier thread to execute another virtual thread.

For example:

```
Thread.startVirtualThread(() -> {
    callExternalService();
});
```

If `callExternalService()` performs a supported blocking operation, the virtual thread can unmount while waiting.

The carrier thread can then execute another virtual thread.

This allows applications to handle many concurrent tasks without requiring one platform thread per task.

#### 2.2 The Synchronization Problem Before Java 24

Java provides synchronization through the `synchronized` keyword.

Consider:

```
public synchronized void processPayment() {
    callExternalPaymentService();
}
```

The synchronized method acquires the object's monitor before executing its body.

Before Java 24, a virtual thread performing a blocking operation while executing inside a synchronized method or block could not unmount from its carrier thread.

The carrier thread remained occupied until the virtual thread could continue and release the monitor.

This situation was called **thread pinning**.

#### 2.3 Why Was This a Problem?

Consider an application handling many concurrent requests using virtual threads.

If many requests execute synchronized code that performs blocking operations, carrier threads can become occupied by virtual threads that are waiting.

As a result:

* Fewer carrier threads remain available.
* Other virtual threads may have to wait for execution resources.
* Throughput can decrease under high concurrency.
* The scalability advantage of virtual threads can be reduced.

The issue was particularly relevant when synchronized sections included database calls, network requests, or other blocking operations.

### 3. What Changed in Java 24?

JEP 491 changed the JVM's monitor implementation to allow virtual threads to release their carrier threads while blocking inside synchronized methods and blocks.

#### Before Java 24

```
       Virtual Thread
              |
              v
       synchronized
              |
              v
       Blocking Operation
              |
              v
       Virtual Thread Pinned
              |
              v
      Carrier Thread Occupied
              |
              v
     Other Virtual Threads Wait
```

#### Java 24 and Later

```
       Virtual Thread
              |
              v
       synchronized
              |
              v
       Blocking Operation
              |
              v
      Virtual Thread Unmounts
              |
              v
      Carrier Thread Released
              |
              v
    Another Virtual Thread Runs
```

The virtual thread can retain ownership of its Java monitor while unmounted.

When the blocking operation completes, the virtual thread can resume on an available carrier thread and continue executing.

#### Key Difference

| Area                     | Java 21–23                                                 | Java 24–25                                            |
| ------------------------ | ---------------------------------------------------------- | ----------------------------------------------------- |
| `synchronized` method    | Could cause pinning during blocking operations             | Does not cause monitor-related pinning                |
| `synchronized` block     | Could cause pinning during blocking operations             | Does not cause monitor-related pinning                |
| Carrier thread           | Could remain occupied while the virtual thread was blocked | Can be released while the virtual thread is blocked   |
| Monitor ownership        | Associated with the virtual thread's execution constraints | Can be retained while the virtual thread is unmounted |
| Application code changes | Sometimes required to avoid problematic pinning            | Not required for this synchronization limitation      |

### 4. How It Works

#### 4.1 Virtual Thread Execution

A virtual thread runs on a carrier platform thread.

When it encounters a supported blocking operation, the JVM can unmount it from the carrier thread.

The virtual thread's execution state is retained so it can resume later.

#### 4.2 Monitor Ownership

Java monitors provide mutual exclusion.

For example:

```
public synchronized void updateBalance() {
    // Only one thread can execute this method
    // on the same object monitor at a time.
}
```

The JVM must preserve monitor ownership and synchronization semantics even when a virtual thread is unmounted.

Java 24 improves the JVM's monitor implementation to support this behavior.

The virtual thread can:

1. Acquire the monitor.
2. Execute synchronized code.
3. Encounter a supported blocking operation.
4. Unmount from its carrier thread.
5. Resume later on an available carrier thread.
6. Continue executing while retaining the monitor.
7. Release the monitor when the synchronized operation completes.

The monitor is not released merely because the virtual thread unmounts.

This is important because Java's synchronization guarantees must remain intact.

#### 4.3 Why Is This Significant?

Previously, developers sometimes avoided `synchronized` in virtual-thread-based applications because of pinning concerns.

They replaced it with alternatives such as `ReentrantLock`.

Java 24 removes the need for that replacement when the only motivation was avoiding monitor-related pinning.

Developers can now choose synchronization mechanisms based on their actual concurrency requirements.

### 5. Practical Backend Use Cases

#### 5.1 REST APIs Using Virtual Threads

Consider a Spring Boot application handling incoming requests using virtual threads.

A service method may protect shared state using synchronization while performing a blocking operation.

```
public class PaymentService {

    public synchronized PaymentResponse processPayment(
            PaymentRequest request) {

        validateRequest(request);

        PaymentResult result =
                paymentGateway.execute(request);

        return PaymentResponse.from(result);
    }
}
```

Before Java 24, if the gateway operation blocked while the virtual thread held the monitor, the carrier thread could remain occupied.

With Java 24 and later, the virtual thread can unmount while blocked.

However, the synchronized method still holds the monitor during the gateway operation. Other threads attempting to acquire the same monitor must wait.

Therefore, this change improves carrier-thread utilization; it does not eliminate lock contention.

#### 5.2 Database Operations

Consider a service coordinating access to shared state:

```
public class AccountService {

    public synchronized Account getAccount(String accountId) {
        return accountRepository.findById(accountId)
                .orElseThrow();
    }
}
```

If the database operation blocks, Java 24 allows the virtual thread to unmount without retaining its carrier thread merely because it holds the monitor.

However, holding a monitor while waiting for a database response may still serialize access to this object.

The better design is usually to keep synchronized sections short and avoid holding locks across external operations unless the business requirement demands it.

#### 5.3 Legacy Libraries

Many existing Java libraries use synchronized methods and blocks internally.

Before Java 24, these implementations could introduce pinning when used with virtual threads.

With Java 24 and later, synchronized sections in these libraries no longer cause the same carrier-thread pinning issue.

This reduces the need to rewrite existing libraries solely to make them compatible with virtual threads.

Native code and other remaining pinning scenarios still need consideration.

#### 5.4 Event-Driven Backend Applications

Applications consuming events from JMS, Kafka, or other messaging systems may use virtual threads for concurrent processing.

A processing component may use synchronized code to protect shared state.

Java 24 allows virtual threads to unmount when blocked in synchronized code, improving carrier-thread utilization during supported blocking operations.

### 6. Advantages

#### 6.1 Better Virtual Thread Scalability

Virtual threads can release carrier threads while blocked inside synchronized methods and blocks.

This improves the ability to handle high concurrency.

#### 6.2 Existing Synchronization Code Remains Valid

Developers do not need to replace every synchronized method or block with `ReentrantLock`.

Existing synchronization semantics remain unchanged.

#### 6.3 Improved Library Compatibility

Libraries that use synchronized methods and blocks can work more effectively with virtual threads without requiring changes solely to avoid this pinning limitation.

#### 6.4 Better Carrier Thread Utilization

Carrier threads can execute other virtual threads instead of remaining occupied by virtual threads blocked inside synchronized code.

#### 6.5 Simpler Concurrency Design

Developers can select synchronization mechanisms based on their functional requirements rather than avoiding `synchronized` solely because of virtual-thread pinning.

### 7. Limitations and Considerations

#### 7.1 Native Code Can Still Cause Pinning

Java 24 does not eliminate every possible virtual-thread pinning scenario.

A virtual thread can still be pinned when executing native methods through JNI or calling native code through the Foreign Function & Memory API.

This is especially relevant when native code interacts with Java execution in ways that prevent the JVM from safely unmounting the virtual thread.

#### 7.2 Lock Contention Still Exists

Removing monitor-related pinning does not remove the cost of synchronization.

Consider:

```
public synchronized void updateBalance() {
    // Critical section
}
```

Only one thread can execute this synchronized method on the same object monitor at a time.

Other threads must wait for monitor access.

Java 24 improves carrier-thread utilization while waiting, but it does not eliminate contention or make synchronized code execute concurrently.

#### 7.3 Long-Running Critical Sections Remain a Design Concern

Consider:

```
public synchronized void processPayment() {

    validatePayment();

    callExternalBankApi();

    updateTransactionStatus();
}
```

Although the virtual thread can now unmount during the external call, the monitor remains held.

Other threads requiring the same monitor may remain blocked.

Where possible, keep critical sections small and avoid holding shared locks across external network or database operations.

#### 7.4 Native and Foreign Function Integrations Need Attention

Applications using JNI or the Foreign Function & Memory API should continue evaluating their interaction with virtual threads.

Do not assume that every blocking operation can release its carrier thread.

#### 7.5 Virtual Threads Do Not Replace Concurrency Design

Virtual threads simplify concurrent programming, but they do not automatically solve:

* Shared-state race conditions.
* Deadlocks.
* Lock contention.
* Database connection pool exhaustion.
* Downstream service capacity limitations.
* Unbounded concurrency.

These concerns still require proper application design.

### 8. Configuration and Monitoring

#### 8.1 No Additional JVM Flags

JEP 491 is enabled automatically in Java 24 and later.

There is no dedicated JVM option required to enable it.

For a Spring Boot application using virtual threads, the following property enables virtual-thread-based task execution:

```
spring.threads.virtual.enabled=true
```

This property is supported by Spring Boot versions that provide virtual-thread integration.

The JVM version must still be Java 21 or later to support virtual threads.

#### 8.2 Monitor Remaining Pinning

Although synchronized-related pinning is addressed, native-code-related pinning can still occur.

Java Flight Recorder provides the `jdk.VirtualThreadPinned` event for observing relevant pinning activity.

For example:

```
java \
  -XX:StartFlightRecording=filename=virtual-threads.jfr,settings=profile \
  -jar application.jar
```

Analyze the recording using Java Mission Control or another JFR-compatible tool.

Look for:

* Virtual-thread pinning events.
* Native method execution.
* Long-running blocking operations.
* Carrier-thread utilization.
* Application throughput and latency.

#### 8.3 Metrics to Monitor

| Metric                          | Purpose                                   |
| ------------------------------- | ----------------------------------------- |
| Active virtual threads          | Understand application concurrency.       |
| Carrier thread utilization      | Understand platform-thread availability.  |
| Request latency                 | Identify concurrency bottlenecks.         |
| Request throughput              | Evaluate scalability under load.          |
| JFR pinning events              | Identify remaining pinning scenarios.     |
| Lock contention                 | Detect synchronization bottlenecks.       |
| Database connection utilization | Identify downstream resource constraints. |

### 9. Compatibility and Migration

#### Java 21 to Java 25

| Area                              | Java 21                                 | Java 25                                       |
| --------------------------------- | --------------------------------------- | --------------------------------------------- |
| Virtual threads                   | Supported                               | Supported                                     |
| Blocking inside synchronized code | Could pin carrier threads               | Can unmount from carrier threads              |
| Monitor ownership                 | Preserved                               | Preserved across unmounting                   |
| Native method pinning             | Possible                                | Still possible                                |
| Application code changes          | Sometimes needed to work around pinning | Not required for synchronized-related pinning |
| JVM configuration                 | Virtual-thread support required         | No additional JEP-specific configuration      |

#### Migration Recommendation

For applications upgrading from Java 21 to Java 25:

1. Identify code where `synchronized` was replaced with `ReentrantLock` specifically to avoid virtual-thread pinning.
2. Review whether those replacements are still necessary.
3. Retain `ReentrantLock` where its additional capabilities are useful.
4. Review native integrations for remaining pinning scenarios.
5. Test virtual-thread workloads under realistic concurrency.
6. Monitor throughput, latency, and lock contention.

Do not mechanically replace every `ReentrantLock` with `synchronized`. Choose the appropriate synchronization mechanism based on the requirements of the code.

#### Should We Still Avoid `synchronized`?

No, not solely because of virtual-thread pinning on Java 24 and later.

Use `synchronized` when intrinsic monitor semantics are appropriate.

Use `ReentrantLock` when you need capabilities such as:

* Explicit lock acquisition and release.
* Interruptible lock acquisition.
* Timed lock acquisition.
* Multiple condition variables.
* More advanced lock management.

### 10. Summary

JEP 491, introduced in Java 24, improves virtual-thread scalability by allowing virtual threads to unmount from carrier threads while blocked inside synchronized methods and blocks.

Previously, such blocking operations could pin carrier threads and reduce the scalability benefits of virtual threads.

Java 24 removes this monitor-related limitation without changing Java synchronization semantics.

For backend applications using Spring Boot virtual threads, this means existing synchronized code and libraries can work more effectively without requiring widespread changes to `ReentrantLock`.

The key takeaway is that **Java 24 allows developers to use `synchronized` with virtual threads without the previous carrier-thread pinning concern, while native-code-related pinning and ordinary lock contention remain important considerations.**

### 11. References

* [JEP 491 – Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
* [JEP 444 – Virtual Threads](https://openjdk.org/jeps/444)
* [Java 25 – Virtual Threads](https://docs.oracle.com/en/java/javase/25/core/virtual-threads.html)
* [Java 25 – Java Flight Recorder](https://docs.oracle.com/en/java/javase/25/jfapi/)
* [Spring Boot – Virtual Threads](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html)
* [Quarkus – Virtual Thread Support and Pinning](https://quarkus.io/guides/virtual-threads/)
