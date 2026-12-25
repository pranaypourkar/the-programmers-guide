# Generational Shenandoah

### Overview

**JEP:** 521 – Generational Shenandoah\
**Status:** Final\
**Introduced in:** Java 25\
**Related JEP:** JEP 404 – Generational Shenandoah (Experimental)

Java 25 promotes Generational Shenandoah from an experimental feature to a fully supported product feature.

Shenandoah is a low-pause garbage collector that performs most garbage collection work concurrently with application execution.

Traditionally, Shenandoah used a single-generation heap, treating short-lived and long-lived objects within the same collection model.

Generational Shenandoah introduces separate young and old generations, allowing the collector to focus more frequently on young objects while collecting long-lived objects less frequently.

This approach is based on the generational hypothesis:

> Most objects become unreachable shortly after they are created, while objects that survive longer tend to remain alive for longer periods.

By exploiting this behavior, Generational Shenandoah aims to improve throughput, allocation efficiency, and resilience under allocation-heavy workloads while retaining Shenandoah's low-pause characteristics.

**Important:** Generational mode is a product feature in Java 25, but it is not enabled by default. It must be explicitly selected.

### Problem Statement

#### How traditional garbage collection works

Java applications continuously allocate objects in heap memory.

Consider a backend service processing payment requests:

```
public PaymentResult processPayment(PaymentRequest request) {

    PaymentValidationResult validation =
            validator.validate(request);

    FeeCalculationResult fees =
            feeCalculator.calculate(request);

    PaymentTransaction transaction =
            transactionService.create(request, fees);

    return paymentExecutor.execute(transaction);
}
```

During a single request, the application may create many temporary objects:

* Validation results.
* Intermediate calculation objects.
* DTOs and response objects.
* Logging and formatting objects.
* Temporary collections.

Most of these objects become eligible for garbage collection after the request completes.

However, other objects may remain reachable for much longer:

* Application configuration.
* Spring singleton beans.
* Connection pools.
* Caches.
* Shared reference data.

These two object categories have very different lifetimes.

#### Limitations of a single-generation approach

A non-generational collector does not use separate young and old generations to prioritize collection based on object age.

Consequently, collection work may involve examining a larger portion of the heap even when most newly allocated objects are short-lived.

For applications with high allocation rates, repeatedly processing long-lived objects can introduce unnecessary collection work.

#### Why generational collection helps

Generational garbage collection separates objects based on their lifetime.

* **Young generation:** Contains recently allocated objects. It is collected more frequently.
* **Old generation:** Contains objects that have survived long enough to be promoted. It is collected less frequently.

This allows the collector to focus on the area where garbage is more likely to accumulate.

Generational Shenandoah brings this approach to the Shenandoah collector.

### What's New in Java 25

#### 1. Generational heap support

Java 25 introduces product support for maintaining separate young and old generations in Shenandoah.

The collector can perform young-generation collections more frequently without repeatedly collecting the entire heap.

Long-lived objects are retained in the old generation and processed according to the collector's old-generation collection strategy.

#### 2. Improved throughput potential

Young objects typically have a higher probability of becoming unreachable than old objects.

By focusing collection effort on the young generation, the collector can reduce unnecessary work on long-lived objects.

This can improve sustainable throughput for allocation-heavy applications.

#### 3. Improved resilience under allocation pressure

Backend services may experience sudden increases in object allocation because of:

* Traffic spikes.
* Batch processing.
* Large request payloads.
* Transaction processing.
* Data transformation.
* High-volume messaging.

Generational collection can help handle these workloads more efficiently by collecting short-lived objects more frequently.

#### 4. Shenandoah's low-pause characteristics are retained

Shenandoah continues to perform most garbage collection work concurrently with application threads.

Its approach includes concurrent marking, evacuation, and reference updating, with shorter stop-the-world phases for coordination.

Generational mode adds age-based collection without abandoning the underlying low-pause design.

### How It Works

Generational Shenandoah divides the heap into two logical generations.

#### 1. Young generation

Newly allocated objects are initially placed in the young generation.

Examples include:

* Request-scoped DTOs.
* Temporary collections.
* Intermediate calculation objects.
* Short-lived response objects.

The young generation is collected more frequently because it is expected to contain a higher proportion of unreachable objects.

Objects that remain reachable through collection cycles may be promoted to the old generation.

#### 2. Old generation

Objects that survive long enough are promoted to the old generation.

Typical examples include:

* Long-lived application objects.
* Shared caches.
* Configuration data.
* Persistent in-memory reference data.

The old generation is collected less frequently because it generally contains objects with longer lifetimes.

#### 3. Cross-generation references

Objects in one generation can reference objects in another generation.

For example, a long-lived application cache may reference an object allocated later.

The garbage collector must correctly track these relationships when collecting a generation independently.

Generational Shenandoah uses the necessary tracking and barriers to preserve object reachability across generations.

This is essential for ensuring that objects referenced by live application objects are not incorrectly reclaimed.

#### 4. Concurrent collection

Shenandoah performs much of its collection work concurrently with application execution.

The collector coordinates with application threads to identify live objects, reclaim memory, and maintain valid object references.

This design helps keep pause times relatively independent of total heap size, although actual pause durations still depend on workload and runtime conditions.

### Enabling Generational Shenandoah

Generational Shenandoah is available as a product feature in Java 25.

It must be explicitly enabled through JVM options.

#### 1. Basic configuration

```
java \
  -XX:+UseShenandoahGC \
  -XX:ShenandoahGCMode=generational \
  -jar application.jar
```

The options are:

| JVM option                          | Purpose                                  |
| ----------------------------------- | ---------------------------------------- |
| `-XX:+UseShenandoahGC`              | Enables the Shenandoah garbage collector |
| `-XX:ShenandoahGCMode=generational` | Selects generational mode                |

#### 2. Java 24 vs Java 25 configuration

Generational Shenandoah was introduced experimentally in Java 24 through JEP 404.

Java 24 required the experimental VM options to be unlocked:

```
java \
  -XX:+UnlockExperimentalVMOptions \
  -XX:+UseShenandoahGC \
  -XX:ShenandoahGCMode=generational \
  -jar application.jar
```

In Java 25, generational mode is a product feature, so the experimental unlock option is no longer required:

```
java \
  -XX:+UseShenandoahGC \
  -XX:ShenandoahGCMode=generational \
  -jar application.jar
```

#### 3. Verify the selected garbage collector

Use unified JVM logging:

```
java \
  -XX:+UseShenandoahGC \
  -XX:ShenandoahGCMode=generational \
  -Xlog:gc+init \
  -jar application.jar
```

Review the startup logs to confirm that Shenandoah is selected and that generational mode is active.

### Monitoring and GC Logging

Garbage collection logging is important when evaluating Generational Shenandoah.

#### 1. Enable detailed GC logging

```
java \
  -XX:+UseShenandoahGC \
  -XX:ShenandoahGCMode=generational \
  -Xlog:gc*,gc+ergo=debug,safepoint:file=gc.log:time,uptime,level,tags \
  -jar application.jar
```

This captures garbage collection activity, collector decisions, and safepoint information.

#### 2. What to observe

| Metric                 | What to investigate                                 |
| ---------------------- | --------------------------------------------------- |
| Young GC frequency     | How frequently young-generation collections occur   |
| Old GC activity        | How often old-generation collection is triggered    |
| GC pause duration      | Stop-the-world time during collection               |
| Allocation rate        | Amount of memory allocated by the application       |
| Heap occupancy         | Memory usage across collection cycles               |
| Concurrent GC activity | CPU and execution overhead of concurrent collection |
| Application throughput | Requests or transactions processed per second       |
| Request latency        | Impact on p95 and p99 response times                |

For deeper analysis, Java Flight Recorder (JFR) can be used alongside GC logs and application metrics.

### Practical Backend Use Cases

#### 1. Spring Boot microservices

Spring Boot services create many short-lived objects while processing requests.

Examples include:

* Request and response DTOs.
* Validation results.
* Serialization and deserialization objects.
* Intermediate service-layer objects.
* Temporary collections.

A service with high request throughput may generate a substantial amount of short-lived garbage.

Generational Shenandoah can focus more frequently on collecting these objects while retaining longer-lived application objects in the old generation.

#### 2. Payment processing services

Payment services often execute several processing steps for each transaction:

1. Request validation.
2. Account and beneficiary lookup.
3. Limit validation.
4. Fee calculation.
5. Transaction creation.
6. Response generation.

These operations can create many temporary objects.

For services with high allocation rates, generational collection may reduce the amount of work spent repeatedly processing long-lived objects.

#### 3. Event-driven applications

Applications consuming messages from JMS, Kafka, or other messaging platforms may continuously allocate temporary objects.

Examples include:

* Message payloads.
* Event metadata.
* Deserialized domain objects.
* Processing results.
* Retry and error-handling objects.

Generational Shenandoah may help workloads where most message-processing objects become unreachable shortly after processing.

#### 4. Batch processing

Batch applications frequently create temporary objects while processing large datasets.

For example:

* Transaction reconciliation.
* Statement generation.
* Data transformation.
* Bulk account updates.
* Report generation.

Generational collection can focus on short-lived processing objects while keeping long-lived application data separate.

### Advantages

* **Better allocation efficiency:** Focuses collection effort on recently allocated objects.
* **Improved throughput potential:** Avoids repeatedly processing long-lived objects during young-generation collections.
* **Low-pause design:** Retains Shenandoah's concurrent collection approach.
* **Improved allocation-heavy workload handling:** Useful for applications that create large numbers of temporary objects.
* **Better workload resilience:** Can improve behavior during periods of increased allocation pressure.
* **Production-ready support:** Generational mode is no longer experimental in Java 25.

### Limitations and Considerations

#### 1. Not enabled by default

Java 25 does not automatically enable generational Shenandoah.

The application must explicitly select it:

```
-XX:+UseShenandoahGC
-XX:ShenandoahGCMode=generational
```

Without the generational mode option, Shenandoah uses its default single-generation mode.

#### 2. Additional memory-management overhead

Maintaining separate generations requires additional tracking and collection work.

The performance benefit depends on the application's allocation patterns and object lifetimes.

Applications with different object-lifetime characteristics may see different results.

#### 3. CPU consumption

Shenandoah performs substantial collection work concurrently with application threads.

Although this helps reduce pause times, concurrent collection consumes CPU resources.

In CPU-constrained containers, this overhead should be considered when evaluating application throughput.

#### 4. Generational mode has specific tuning constraints

The Java 25 launcher documentation specifies that generational Shenandoah supports the default adaptive heuristic.

Other Shenandoah heuristics, such as `static` and `compact`, are not supported in generational mode.

Avoid applying tuning options from traditional single-generation Shenandoah without checking their compatibility.

#### 5. Not every workload benefits

Applications with low allocation rates or workloads dominated by long-lived objects may not benefit significantly.

The feature should be evaluated using realistic application traffic and heap behavior.

#### 6. JDK distribution support

Shenandoah availability depends on the JDK distribution and platform.

Verify that the selected Java 25 runtime includes Shenandoah before deploying with these options.

### Generational Shenandoah vs Other Garbage Collectors

| Area                    | G1 GC                                        | ZGC                                 | Generational Shenandoah                          |
| ----------------------- | -------------------------------------------- | ----------------------------------- | ------------------------------------------------ |
| Collection approach     | Region-based, generational                   | Concurrent, generational in Java 25 | Concurrent, generational                         |
| Primary focus           | Balanced throughput and latency              | Very low latency                    | Very low pause times                             |
| Generational collection | Yes                                          | Yes                                 | Yes                                              |
| Concurrent collection   | Several major phases are concurrent          | Extensive concurrent work           | Extensive concurrent work                        |
| Application pauses      | Depends on workload and tuning               | Designed for very short pauses      | Designed for very short pauses                   |
| Main consideration      | Balance between throughput and pause targets | CPU and memory overhead             | CPU overhead and generational tuning constraints |

No collector is universally better.

The appropriate choice depends on:

* Application allocation rate.
* Heap size.
* Object lifetime distribution.
* CPU availability.
* Latency requirements.
* Throughput requirements.
* JDK distribution and platform.

Benchmark the actual application before choosing a collector.

### Java 24 vs Java 25

| Area                       | Java 24                                                    | Java 25                                        |
| -------------------------- | ---------------------------------------------------------- | ---------------------------------------------- |
| Generational Shenandoah    | Experimental feature through JEP 404                       | Product feature through JEP 521                |
| Experimental unlock        | Required                                                   | Not required                                   |
| Generational mode          | Available experimentally                                   | Available as a supported product feature       |
| Configuration              | `-XX:+UnlockExperimentalVMOptions` plus Shenandoah options | Shenandoah options without experimental unlock |
| Default Shenandoah mode    | Single-generation                                          | Still single-generation                        |
| Application source changes | Not required                                               | Not required                                   |

### Compatibility and Migration

#### Java version compatibility

<table data-header-hidden><thead><tr><th width="200"></th><th></th></tr></thead><tbody><tr><td>Java version</td><td>Generational Shenandoah support</td></tr><tr><td>Java 21</td><td>Not available as an upstream OpenJDK feature</td></tr><tr><td>Java 22</td><td>Not available as an upstream OpenJDK feature</td></tr><tr><td>Java 23</td><td>Not available as an upstream OpenJDK feature</td></tr><tr><td>Java 24</td><td>Experimental through JEP 404</td></tr><tr><td>Java 25</td><td>Final through JEP 521</td></tr></tbody></table>

#### Migration considerations

No Java source-code changes are required.

For applications migrating from Java 24 to Java 25:

1. Upgrade to a Java 25 distribution that includes Shenandoah.
2. Remove `-XX:+UnlockExperimentalVMOptions` from the generational Shenandoah configuration.
3. Retain `-XX:+UseShenandoahGC`.
4. Retain `-XX:ShenandoahGCMode=generational`.
5. Validate GC logs and application performance.
6. Compare throughput, allocation behavior, and p95/p99 latency.

Generational mode remains opt-in, so explicitly configure it if the application should use it.

### Summary

JEP 521 promotes Generational Shenandoah from an experimental feature in Java 24 to a product feature in Java 25.

It introduces young and old generations into Shenandoah, allowing the collector to focus more frequently on short-lived objects while handling long-lived objects separately.

For backend services with high allocation rates, such as Spring Boot microservices, payment processing systems, event-driven applications, and batch workloads, this can improve throughput and memory-management efficiency while retaining Shenandoah's low-pause design.

Enable it using:

```
-XX:+UseShenandoahGC
-XX:ShenandoahGCMode=generational
```

Generational mode is not enabled by default. Benchmark it against G1 and ZGC using realistic application workloads before adopting it in production.

### References

* [JEP 521 – Generational Shenandoah](https://openjdk.org/jeps/521)
* [JEP 404 – Generational Shenandoah (Experimental)](https://openjdk.org/jeps/404)
* [Java 25 `java` Command Documentation](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)
* [Shenandoah Garbage Collector – OpenJDK](https://wiki.openjdk.org/display/shenandoah)
* [Red Hat – A Beginner's Guide to the Shenandoah Garbage Collector](https://developers.redhat.com/articles/2024/05/28/beginners-guide-shenandoah-garbage-collector)
