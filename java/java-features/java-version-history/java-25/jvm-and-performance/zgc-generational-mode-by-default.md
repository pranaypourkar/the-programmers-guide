# ZGC: Generational Mode by Default



<table data-header-hidden><thead><tr><th width="305"></th><th></th></tr></thead><tbody><tr><td>Property</td><td>Details</td></tr><tr><td>JEP</td><td><a href="https://openjdk.org/jeps/474">JEP 474 – ZGC: Generational Mode by Default</a></td></tr><tr><td>Introduced</td><td>Java 23</td></tr><tr><td>Status</td><td>Final</td></tr><tr><td>Original generational implementation</td><td>Java 21 – JEP 439</td></tr><tr><td>Related change</td><td>Java 24 – JEP 490</td></tr><tr><td>Category</td><td>JVM and Performance</td></tr></tbody></table>

### 1. Overview

Java 23 changed the default operating mode of the Z Garbage Collector (ZGC) to **Generational ZGC**.

Generational garbage collection is based on the observation that most objects created by an application become unreachable shortly after allocation, while a smaller proportion survive for a long time.

Instead of treating the entire heap uniformly, a generational collector manages objects according to their lifetime:

* **Young Generation:** Holds recently allocated objects that are more likely to become unreachable quickly.
* **Old Generation:** Holds objects that have survived long enough to be considered long-lived.

This allows the collector to focus more frequently on short-lived objects while handling long-lived objects separately.

Generational ZGC was initially introduced as an optional mode in Java 21. Java 23 made it the default, and Java 24 subsequently removed the non-generational mode.

### 2. Problem Statement

Before generational ZGC, ZGC operated as a non-generational collector.

Although it was designed for low-latency applications and performed most expensive garbage collection work concurrently, it did not distinguish between short-lived and long-lived objects.

Consider a typical backend application processing thousands of requests:

```
public PaymentResponse processPayment(PaymentRequest request) {

    Payment payment = paymentMapper.toEntity(request);

    paymentRepository.save(payment);

    return paymentMapper.toResponse(payment);
}
```

During request processing, the application creates several temporary objects:

* Request and response DTOs.
* Mapper and validation objects.
* Intermediate collections.
* Logging and serialization objects.
* Temporary calculation results.

Most of these objects become eligible for garbage collection after request processing.

However, other objects, such as application configuration, caches, and shared reference data, may remain alive for a long time.

A non-generational collector does not exploit this difference in object lifetimes in the same way as a generational collector.

**The challenge:** Reduce the cost of managing frequently allocated, short-lived objects without sacrificing ZGC's low-latency design.

### 3. What Changed in Java 25?

The evolution of ZGC across Java versions is important.

<table data-header-hidden><thead><tr><th width="133"></th><th></th></tr></thead><tbody><tr><td>Java version</td><td>Change</td></tr><tr><td>Java 21</td><td>Generational ZGC introduced as an optional mode through JEP 439.</td></tr><tr><td>Java 22</td><td>Generational ZGC continued to be available as an option.</td></tr><tr><td>Java 23</td><td>JEP 474 made Generational ZGC the default. Non-generational mode was deprecated for removal.</td></tr><tr><td>Java 24</td><td>JEP 490 removed non-generational ZGC.</td></tr><tr><td>Java 25</td><td>Generational ZGC remains the supported ZGC implementation.</td></tr></tbody></table>

The main change in Java 23 was the default behavior. Java 24 completed the transition by removing the legacy mode.

#### Java 21 and Java 22

Generational ZGC had to be explicitly enabled:

```
java -XX:+UseZGC -XX:+ZGenerational -jar application.jar
```

Without the generational option, ZGC used its non-generational implementation.

#### Java 23

Generational mode became the default when ZGC was selected:

```
java -XX:+UseZGC -jar application.jar
```

The legacy non-generational mode could still be selected using:

```
java -XX:+UseZGC -XX:-ZGenerational -jar application.jar
```

However, that mode was deprecated for removal.

#### Java 24 and Java 25

The non-generational implementation was removed in Java 24.

The recommended configuration is simply:

```
java -XX:+UseZGC -jar application.jar
```

There is no longer a need to specify `-XX:+ZGenerational`.

### 4. How Generational ZGC Works

Generational ZGC divides the heap into two logical generations:

1. Young Generation
2. Old Generation

#### 4.1 Young Generation

Newly allocated objects are initially placed in the young generation.

Most application objects have short lifetimes, so many of them become unreachable before they need to be promoted.

The collector can reclaim memory associated with these objects without treating the entire heap as one uniform collection area.

#### 4.2 Old Generation

Objects that survive long enough can be promoted to the old generation.

These objects are generally more likely to remain reachable for longer periods.

The collector manages this generation separately, allowing it to avoid repeatedly treating all long-lived objects as short-lived allocation candidates.

#### 4.3 Collection Behavior

The collector performs collection work for the generations independently, according to their allocation and collection requirements.

This allows young-generation garbage collection to occur without requiring every collection to process the old generation.

ZGC continues to perform its expensive garbage collection work concurrently with application threads, keeping application pauses short.

#### Simplified Architecture

```
             Java Application
                    |
                    v
             Object Allocation
                    |
                    v
             Young Generation
                    |
             +------+------+
             |             |
        Object dies    Object survives
             |             |
             v             v
       Memory reclaimed   Promotion
                           |
                           v
                    Old Generation
                           |
                           v
                  Old Generation GC
```

The key principle is that the collector can focus on the generation most likely to contain reclaimable objects.

### 5. Generational Garbage Collection: Why It Matters

Generational collection is based on the **weak generational hypothesis**:

> Most objects become unreachable shortly after they are created.

Consider a backend service handling a high volume of payment requests.

For each request, the application may create:

* Request DTOs.
* Validation results.
* Intermediate calculation objects.
* Serialization buffers.
* Response DTOs.

Most of these objects are short-lived.

Meanwhile, objects such as application configuration, shared reference data, and long-lived cache entries may survive much longer.

Generational collection exploits this difference.

#### Example Object Lifetimes

| Object                    | Typical lifetime | Expected generation |
| ------------------------- | ---------------- | ------------------- |
| Request DTO               | Short            | Young               |
| Response DTO              | Short            | Young               |
| Validation result         | Short            | Young               |
| Temporary collection      | Short            | Young               |
| Application configuration | Long             | Old                 |
| Shared reference data     | Long             | Old                 |
| Long-lived cache entry    | Potentially long | Old                 |

These are illustrative classifications, not guarantees. Actual promotion depends on the collector's runtime decisions.

### 6. Practical Backend Use Cases

#### 6.1 High-Throughput REST APIs

Backend services frequently create temporary objects while processing HTTP requests.

Examples include:

* Request and response models.
* JSON serialization and deserialization objects.
* Validation objects.
* Intermediate mapping results.

Generational ZGC can manage short-lived allocations more efficiently by focusing collection activity on the young generation.

#### 6.2 Payment Processing Services

Payment processing often involves several temporary objects:

* Payment request models.
* Validation results.
* Fee and limit calculation objects.
* Transaction response objects.
* Intermediate mapping structures.

Most temporary objects become unreachable after the transaction completes.

Generational collection can exploit these short object lifetimes.

#### 6.3 Event-Driven Applications

Applications consuming events from Kafka, JMS, or other messaging systems frequently allocate temporary objects for:

* Message deserialization.
* Event transformation.
* Validation.
* Processing context.
* Event response generation.

These workloads can benefit from generational collection when allocation rates are high and most objects are short-lived.

#### 6.4 Microservices with Large Heaps

Microservices maintaining substantial in-memory data may have a mixture of short-lived request objects and long-lived application state.

Generational ZGC separates these allocation lifetimes, allowing the collector to manage them differently.

The actual performance benefit depends on the application's allocation rate, live-set size, heap configuration, and CPU resources.

### 7. Advantages

#### 7.1 Better Handling of Short-Lived Objects

The collector can focus more frequently on the young generation, where a large proportion of allocated objects may already be unreachable.

#### 7.2 Improved Resource Efficiency

Generational ZGC can reduce the work associated with collecting short-lived objects compared with non-generational ZGC.

#### 7.3 Retains ZGC's Low-Latency Characteristics

ZGC continues to perform expensive garbage collection work concurrently with application execution.

It remains suitable for workloads with strict latency requirements.

#### 7.4 Simplified Configuration

Java 23 made generational mode the default, removing the need for an additional flag to enable it.

Java 24 removed the legacy non-generational implementation, simplifying the available configuration further.

### 8. Limitations and Considerations

#### 8.1 Not Every Workload Benefits Equally

Generational ZGC is designed to benefit workloads with a high proportion of short-lived objects.

Applications with unusual object-lifetime distributions may see different results.

#### 8.2 CPU Consumption

ZGC performs substantial work concurrently with application threads.

This can consume CPU resources that would otherwise be available to application processing.

For CPU-constrained containers, measure the impact under realistic load.

#### 8.3 Heap Sizing Still Matters

ZGC requires sufficient heap capacity to accommodate:

* The application's live object set.
* New allocations while garbage collection is running.
* Temporary memory requirements during collection.

An insufficient maximum heap can cause allocation stalls and negatively affect application performance.

#### 8.4 Low Latency Does Not Mean Zero Pauses

ZGC is designed to keep pauses very short, but it does not eliminate all application pauses.

Actual behavior depends on workload characteristics and runtime conditions.

#### 8.5 Benchmark Before Changing the Collector

Generational ZGC is not automatically the best collector for every service.

G1 remains the default garbage collector on typical server-class configurations.

Evaluate ZGC against G1 using representative workloads and production-like resource limits.

### 9. Configuration and Monitoring

#### 9.1 Enable ZGC

For Java 25:

```
java \
  -XX:+UseZGC \
  -Xms2g \
  -Xmx4g \
  -jar application.jar
```

The heap sizes above are illustrative. Select values based on the application's live-set size, allocation rate, and container memory limits.

No separate generational flag is required.

#### 9.2 Enable Garbage Collection Logging

Use unified JVM logging to inspect garbage collection activity:

```
java \
  -XX:+UseZGC \
  -Xlog:gc*,safepoint:file=gc.log:time,uptime,level,tags \
  -jar application.jar
```

This provides information about:

* Garbage collection cycles.
* Young and old generation activity.
* Heap usage.
* Collection durations.
* Safepoint activity.

#### 9.3 Monitor Relevant Metrics

For backend services, monitor:

<table data-header-hidden><thead><tr><th width="257"></th><th></th></tr></thead><tbody><tr><td>Metric</td><td>Why it matters</td></tr><tr><td>GC cycle duration</td><td>Understand collection activity.</td></tr><tr><td>GC pause duration</td><td>Evaluate application latency impact.</td></tr><tr><td>Allocation rate</td><td>Identify high object creation rates.</td></tr><tr><td>Heap usage</td><td>Understand memory consumption.</td></tr><tr><td>Live-set size</td><td>Estimate the memory occupied by reachable objects.</td></tr><tr><td>CPU utilization</td><td>Identify GC CPU overhead.</td></tr><tr><td>Request latency</td><td>Correlate GC behavior with API performance.</td></tr><tr><td>Container memory usage</td><td>Ensure the JVM remains within its memory limit.</td></tr></tbody></table>

Compare these metrics under equivalent traffic and resource conditions when evaluating G1 and ZGC.

### 10. Compatibility and Migration

#### Java 21 to Java 25

If an application explicitly enabled generational ZGC in Java 21:

```
-XX:+UseZGC -XX:+ZGenerational
```

The Java 25 configuration can be simplified to:

```
-XX:+UseZGC
```

If an application previously relied on non-generational ZGC:

```
-XX:+UseZGC -XX:-ZGenerational
```

that configuration must be removed because non-generational ZGC was removed in Java 24.

#### Application Code Changes

No application source-code changes are required.

This is a JVM-level garbage collector enhancement.

#### Maven Configuration

No Maven compiler or dependency changes are required.

Configure ZGC through the JVM arguments used to start the application.

For example, when running a Spring Boot application:

```
java \
  -XX:+UseZGC \
  -Xms2g \
  -Xmx4g \
  -jar target/application.jar
```

For containerized deployments, configure the JVM arguments through the container entrypoint or deployment configuration.

### 11. Summary

Generational ZGC became the default ZGC mode in Java 23 and the only available ZGC mode from Java 24 onward.

It exploits the weak generational hypothesis by managing short-lived and long-lived objects separately.

For backend services with high allocation rates, particularly REST APIs, payment processing systems, and event-driven applications, this can improve garbage collection efficiency while retaining ZGC's low-latency design.

The main configuration change for Java 25 is straightforward:

```
-XX:+UseZGC
```

However, ZGC should be selected based on measured application requirements rather than assumed performance improvements.

### 12. References

* [JEP 474 – ZGC: Generational Mode by Default](https://openjdk.org/jeps/474)
* [JEP 439 – Generational ZGC](https://openjdk.org/jeps/439)
* [JEP 490 – ZGC: Remove the Non-Generational Mode](https://openjdk.org/jeps/490)
* [Java 25 – HotSpot Virtual Machine Garbage Collection Tuning Guide](https://docs.oracle.com/en/java/javase/25/gctuning/hotspot-virtual-machine-garbage-collection-tuning-guide.pdf)
* [Java 23 – Significant Changes in the JDK](https://docs.oracle.com/en/java/javase/23/migrate/significant-changes-jdk-release.html)
