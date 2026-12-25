# JFR Method Timing and Tracing

**JEP:** 520\
**Status:** Final\
**Introduced in:** Java 25\
**Category:** Monitoring and Diagnostics

### 1. Overview

Java 25 enhances JDK Flight Recorder (JFR) with **method-level timing and tracing** through bytecode instrumentation.

Before Java 25, developers commonly relied on sampling profilers, Java agents, custom instrumentation, or JDK Mission Control to investigate method-level performance. Sampling is useful for identifying frequently executing code, but it does not capture every invocation or provide precise timing for a selected method.

JEP 520 introduces two JFR events:

* `jdk.MethodTiming` — records aggregated execution statistics for selected methods.
* `jdk.MethodTrace` — records individual method invocations, including their execution duration and stack trace.

Methods can be selected using filters based on class names, method names, or annotations. This allows developers to investigate specific application methods without changing source code or installing a separate Java agent.

### 2. Problem Statement

Consider a payment service where a particular operation occasionally takes longer than expected.

```
PaymentController
    |
    v
PaymentService.processPayment()
    |
    +--> validatePayment()
    |
    +--> checkTransactionLimit()
    |
    +--> accountService.getAccount()
    |
    +--> paymentRepository.save()
    |
    +--> notificationService.send()
```

A sampling profiler can identify methods that frequently appear in execution samples. However, it may not tell us:

* How many times a particular method was invoked.
* The approximate execution time accumulated by that method.
* Whether a specific invocation was unusually slow.
* Which call path triggered a particular method invocation.

Developers may introduce logging, custom timers, or instrumentation to investigate these problems. This requires additional code or tooling and can complicate production diagnosis.

JEP 520 addresses this by allowing JFR to instrument selected methods and record timing and tracing information.

### 3. What's New in Java 25

Java 25 introduces two new JFR events.

| Event              | Purpose                      | Recorded information                                |
| ------------------ | ---------------------------- | --------------------------------------------------- |
| `jdk.MethodTiming` | Aggregate method timing      | Invocation count and timing statistics              |
| `jdk.MethodTrace`  | Trace individual invocations | Method, duration, timestamp, thread and stack trace |

Both events support method filters.

#### 3.1 Method Timing

`jdk.MethodTiming` records aggregated execution statistics for selected methods.

It helps answer questions such as:

* How frequently is this method invoked?
* What is its average execution time?
* What are its minimum and maximum execution times?
* Which selected methods contribute significantly to execution time?

Example output:

```
Method Timing

Timed Method                         Invocations  Average Time
--------------------------------------------------------------
PaymentService.processPayment()              500      12.50 ms
AccountService.getAccount()                  500       4.20 ms
PaymentRepository.save()                     500       6.10 ms
NotificationService.send()                   500       2.30 ms
```

The output is illustrative. Actual columns and values depend on the recording and JDK tooling.

Method timing is useful when you need aggregated statistics rather than an event for every invocation.

#### 3.2 Method Tracing

`jdk.MethodTrace` records individual invocations of selected methods.

Each recorded event can contain:

* Method name.
* Invocation start time.
* Execution duration.
* Event thread.
* Stack trace identifying the caller.

For example, suppose you want to understand what causes `HashMap.resize()` to execute.

```
java \
  '-XX:StartFlightRecording:jdk.MethodTrace#filter=java.util.HashMap::resize,filename=method-trace.jfr' \
  -jar application.jar
```

After the application has executed the relevant code, inspect the recording:

```
jfr print --events jdk.MethodTrace --stack-depth 20 method-trace.jfr
```

The resulting trace can show the caller chain that led to the selected method.

This is useful when investigating unexpected method execution, expensive operations, or particular code paths.

### 4. How It Works

JFR uses bytecode instrumentation to collect timing and tracing information for selected methods.

At a high level, the process works as follows:

1. Configure JFR with a method filter.
2. The JVM identifies methods matching the filter.
3. The JVM instruments the selected methods.
4. Method execution generates timing or tracing information.
5. JFR records the resulting events.
6. Developers inspect the recording using JFR tooling or JDK Mission Control.

The instrumentation is performed by the JVM. Application source code does not need to be modified.

#### 4.1 Method Filter Syntax

The filter supports multiple target types:

| Filter type      | Example                                      | Meaning                                                |
| ---------------- | -------------------------------------------- | ------------------------------------------------------ |
| Class            | `com.example.PaymentService`                 | Select methods in the specified class                  |
| Class and method | `com.example.PaymentService::processPayment` | Select a particular method                             |
| Method name      | `::<clinit>`                                 | Select methods with the specified name                 |
| Annotation       | `@jakarta.ws.rs.GET`                         | Select methods annotated with the specified annotation |

Multiple filters can be separated using semicolons.

For example:

```
com.example.PaymentService::processPayment;
com.example.AccountService::getAccount
```

The filter grammar supports method names, constructors (`<init>`), and static initializers (`<clinit>`).

### 5. Practical Examples

#### 5.1 Measure a Specific Backend Method

Suppose a Spring Boot application has the following service:

```
package com.example.payment;

public class PaymentService {

    public PaymentResult processPayment(PaymentRequest request) {
        // Payment processing logic
        return new PaymentResult();
    }
}
```

To measure the method's execution statistics:

```
java \
  '-XX:StartFlightRecording:jdk.MethodTiming#filter=com.example.payment.PaymentService::processPayment,filename=payment-timing.jfr' \
  -jar application.jar
```

After the recording is available:

```
jfr view method-timing payment-timing.jfr
```

This helps identify whether the selected method is frequently invoked or has a high average execution time.

#### 5.2 Trace a Specific Method

To capture individual invocations of the same method:

```
java \
  '-XX:StartFlightRecording:jdk.MethodTrace#filter=com.example.payment.PaymentService::processPayment,filename=payment-trace.jfr' \
  -jar application.jar
```

Inspect the events:

```
jfr print --events jdk.MethodTrace --stack-depth 20 payment-trace.jfr
```

This helps identify which call paths invoke the method and how long individual invocations take.

#### 5.3 Monitor Methods Using Annotations

Method filters can also target annotations.

For example, to monitor methods annotated with Jakarta REST's `@GET`:

```
java \
  '-XX:StartFlightRecording:jdk.MethodTiming#filter=@jakarta.ws.rs.GET,filename=rest-methods.jfr' \
  -jar application.jar
```

This is useful when you want to monitor a group of methods based on a common annotation rather than listing each method individually.

The annotation must be present on methods that the JVM can identify for instrumentation.

#### 5.4 Monitor an Already Running Application

JFR can also be started dynamically using `jcmd`.

For example, to start method timing for a selected method:

```
jcmd <pid> JFR.start \
  name=PaymentTiming \
  method-timing=com.example.payment.PaymentService::processPayment
```

To start method tracing:

```
jcmd <pid> JFR.start \
  name=PaymentTrace \
  method-trace=com.example.payment.PaymentService::processPayment
```

Dump the recording when the investigation is complete:

```
jcmd <pid> JFR.dump \
  name=PaymentTiming \
  filename=payment-timing.jfr
```

The target JVM must support the relevant JFR settings, and the user running `jcmd` must have permission to access the target process.

### 6. Method Timing vs Method Tracing vs Sampling

These approaches solve related but different diagnostic problems.

| Capability          | Method Sampling           | Method Timing                | Method Tracing                           |
| ------------------- | ------------------------- | ---------------------------- | ---------------------------------------- |
| Collection approach | Periodic stack sampling   | Bytecode instrumentation     | Bytecode instrumentation                 |
| Invocation count    | Estimated from samples    | Aggregated count             | Individual invocation events             |
| Execution duration  | Statistical estimate      | Aggregated timing statistics | Per-invocation duration                  |
| Stack trace         | Sampled stack             | Not the primary purpose      | Recorded for individual events           |
| Best suited for     | Finding CPU hotspots      | Measuring selected methods   | Understanding individual execution paths |
| Instrumentation     | No method instrumentation | Yes                          | Yes                                      |

#### When to Use Each

**Method Sampling**

Use sampling when you do not know where the bottleneck is and want to identify CPU-intensive methods across the application.

**Method Timing**

Use method timing when you already have a shortlist of methods and want aggregated invocation and execution statistics.

**Method Tracing**

Use method tracing when you need to inspect individual invocations and understand their callers and execution paths.

A practical investigation can combine these techniques:

1. Start with sampling to identify potential hotspots.
2. Apply method timing to measure selected methods.
3. Use method tracing to investigate specific execution paths.

### 7. Real-World Backend Use Cases

#### 7.1 Payment Processing

Measure selected payment-processing methods to understand their invocation frequency and execution time.

Possible targets:

* Payment validation.
* Transaction-limit checks.
* Account retrieval.
* Payment persistence.
* External payment integration.

This can help distinguish application processing overhead from time spent waiting for downstream operations.

#### 7.2 Database and External Service Calls

Instrument selected service or repository wrapper methods to understand their execution duration.

For example:

```
PaymentService.processPayment()
    |
    +--> AccountService.getAccount()
    |
    +--> PaymentRepository.save()
    |
    +--> NotificationService.send()
```

Method timing can help identify which selected operation contributes the most elapsed execution time.

However, method timing measures the complete duration of the instrumented method. It does not automatically separate database execution time, network latency, serialization, or other internal operations.

#### 7.3 Application Startup Analysis

Static initializers can sometimes contribute to slow application startup.

You can target them using the `<clinit>` method filter:

```
java \
  '-XX:StartFlightRecording:jdk.MethodTiming#filter=::<clinit>,filename=startup-timing.jfr' \
  -jar application.jar
```

This can help identify expensive static initialization across loaded classes.

#### 7.4 Investigating Unexpected Method Execution

Use method tracing when a method is unexpectedly invoked or when you need to understand which callers trigger it.

For example, tracing a selected internal method can help investigate unexpected cache resizing, initialization, or expensive framework operations.

### 8. Advantages

* **No source-code changes:** JVM instrumentation avoids adding custom timers or logging.
* **No separate Java agent required:** JFR provides the functionality as part of the JDK.
* **Targeted profiling:** Filters let developers focus on selected classes, methods, or annotations.
* **Invocation statistics:** Method timing provides aggregated execution information.
* **Individual invocation visibility:** Method tracing helps investigate specific execution paths.
* **JFR integration:** Results can be inspected using existing JFR tools and compatible analysis tools.

### 9. Limitations and Considerations

#### 9.1 Instrumentation Overhead

Unlike sampling, method timing and tracing instrument selected methods.

Instrumentation introduces runtime overhead. The impact depends on invocation frequency, the number of selected methods, and the type of recording.

Avoid instrumenting large portions of an application without a clear diagnostic objective.

#### 9.2 High-Frequency Methods

Tracing a method invoked thousands or millions of times can generate a large number of events.

This can increase recording size and affect application performance.

Prefer method timing when aggregated statistics are sufficient.

#### 9.3 Method Duration Is Not CPU Time

The recorded method duration represents elapsed execution time, including time spent waiting or blocked.

It should not be interpreted as CPU processing time.

For example, a method waiting for a database response may have a high elapsed duration even when it consumes very little CPU.

#### 9.4 Not a Replacement for Distributed Tracing

JFR method tracing focuses on execution inside a JVM.

It does not automatically provide distributed trace context across services, HTTP requests, messaging systems, or remote dependencies.

Continue using distributed tracing tools such as OpenTelemetry when cross-service request visibility is required.

#### 9.5 No Method Arguments or Field Values

Method timing and tracing are not intended to capture method arguments, return values, or arbitrary object state.

Use appropriate application-level diagnostics when those details are required, while ensuring sensitive information is not exposed.

### 10. Compatibility and Migration

| Version | Availability                |
| ------- | --------------------------- |
| Java 21 | No built-in JEP 520 support |
| Java 22 | No built-in JEP 520 support |
| Java 23 | No built-in JEP 520 support |
| Java 24 | No built-in JEP 520 support |
| Java 25 | Final feature               |

#### Migration Considerations

* No application source-code migration is required.
* No Maven dependency is required.
* No preview feature flag is required.
* Use a Java 25 or later runtime to access the feature.
* Existing JFR recording and analysis workflows can be extended with the new events.
* Validate instrumentation overhead before enabling broad method filters in production.

### 11. Summary

JEP 520 enhances JFR with targeted method-level timing and tracing.

The two new events serve different purposes:

* `jdk.MethodTiming` provides aggregated method execution statistics.
* `jdk.MethodTrace` provides individual invocation details and stack traces.

For backend applications, this is particularly useful when investigating slow service methods, expensive initialization, unexpected method execution, or performance bottlenecks in selected code paths.

Combined with JFR sampling and existing JVM diagnostics, Java 25 provides a more targeted approach to method-level performance investigation without requiring application source-code modifications.

### 12. References

* [JEP 520 – JFR Method Timing & Tracing](https://openjdk.org/jeps/520)
* [Java 25 JFR API Documentation](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jfr/jdk/jfr/package-summary.html)
* [The `jfr` Command – Java 25](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jfr.html)
* [Oracle Java 25 Migration Guide](https://docs.oracle.com/en/java/javase/25/migrate/significant-changes-jdk-25.html)
* [What's New for JFR in JDK 25 – Inside.java](https://inside.java/2025/06/03/new-jfr-jdk25/)
