# JFR Cooperative Sampling

### Overview

**JEP:** 518 – JFR Cooperative Sampling\
**Status:** Final\
**Introduced in:** Java 25\
**Related technology:** Java Flight Recorder (JFR)

Java Flight Recorder (JFR) is a built-in JVM monitoring and profiling framework used to collect runtime information about Java applications.

It can capture information such as:

* CPU and execution-time samples.
* Garbage collection activity.
* Thread activity.
* Object allocation.
* Lock contention.
* Application-specific events.

One important JFR capability is execution-time sampling, which periodically captures Java thread stack traces to help identify where application threads spend their time.

Before Java 25, asynchronous stack sampling relied on techniques that could be unsafe or inefficient because the JVM's stack metadata is not always valid when a thread is suspended at an arbitrary execution point.

Java 25 introduces **JFR Cooperative Sampling** through JEP 518.

The enhancement changes how JFR requests and collects thread-stack samples. Instead of attempting to reconstruct a stack trace immediately at an arbitrary execution point, JFR records a lightweight sample request and lets the target thread reach a safepoint before reconstructing its stack.

This improves sampling stability while reducing safepoint bias.

### Problem Statement

#### How JFR execution-time sampling works

JFR periodically samples running Java threads to understand which methods are consuming execution time.

For example, consider a backend service:

```
public PaymentResult processPayment(PaymentRequest request) {
    validate(request);
    calculateFees(request);
    executePayment(request);

    return PaymentResult.success();
}
```

A profiler can periodically capture the thread's call stack while this method executes.

Over many samples, the profiler can estimate which methods account for the largest share of execution time.

This helps identify:

* CPU-intensive methods.
* Frequently executed code paths.
* Expensive business operations.
* Inefficient loops.
* Unexpected method invocation patterns.

However, collecting a reliable stack trace requires the JVM to have valid metadata describing the target thread's execution state.

#### The safepoint problem

A safepoint is a coordinated JVM state at which threads can safely perform certain runtime operations.

At safepoints, the JVM has the information needed for operations such as garbage collection and reliable stack inspection.

Before Java 25, JFR used asynchronous sampling techniques that could suspend threads outside safepoints to reduce sampling bias.

The problem was that stack metadata might not be valid at arbitrary suspension points.

JFR therefore needed heuristics to reconstruct stack traces outside safepoints.

These heuristics introduced two concerns:

1. **Stability:** Reconstructing stack traces using metadata that is not guaranteed to be valid can be risky.
2. **Efficiency:** Performing stack reconstruction outside safepoints requires additional work and complex handling.

#### Why sampling only at safepoints is not enough

A straightforward alternative would be to collect all samples only when threads reach safepoints.

However, this introduces another problem: **safepoint bias**.

Threads do not reach safepoints at perfectly regular intervals.

Some execution paths may reach safepoints frequently, while others may spend long periods executing between them.

If samples are collected only at safepoints, the resulting profile may overrepresent methods that frequently reach safepoints and underrepresent methods that do not.

Java 25 addresses both concerns through cooperative sampling.

### What's New in Java 25

#### 1. Cooperative thread-stack sampling

JEP 518 changes the sampling process so that stack reconstruction happens at safepoints.

When a sample is requested, the sampling thread records lightweight execution information rather than immediately reconstructing the target thread's stack.

The target thread continues execution and processes the request when it reaches a suitable safepoint.

This avoids the need for risky stack-walking heuristics outside safepoints.

#### 2. Reduced safepoint bias

JFR records the target thread's execution position when the sample is requested.

When the target thread later reaches a safepoint, the JVM uses the recorded information to reconstruct a stack trace corresponding to the earlier sample request.

This allows JFR to retain information about where the thread was executing when sampling was requested, instead of simply treating the later safepoint location as the sample location.

The result is safer stack walking without relying exclusively on the execution state at the safepoint.

#### 3. Better support for concurrent stack sampling

The cooperative approach reduces the amount of work that the sampler thread must perform.

Instead of reconstructing every stack immediately, the sampler records requests and allows the target threads to process them at safepoints.

This supports a more scalable sampling design.

#### 4. Safepoint latency visibility

Java 25 also introduces the `jdk.SafepointLatency` JFR event.

This event records the time taken for a thread to reach a safepoint.

It provides useful information when investigating safepoint-related delays and the responsiveness of threads to safepoint requests.

### How It Works

JFR Cooperative Sampling follows a request-and-process model.

#### Traditional sampling approach

Conceptually, the earlier approach worked as follows:

```
JFR Sampler Thread
        |
        v
Select target Java thread
        |
        v
Suspend target thread
        |
        v
Attempt stack reconstruction
outside a safepoint
        |
        v
Use heuristics to interpret
thread execution state
        |
        v
Record execution sample
```

The main challenge was that stack metadata might not be valid at the arbitrary suspension point.

#### Java 25 cooperative sampling approach

The new approach separates sample requesting from stack reconstruction.

```
JFR Sampler Thread
        |
        v
Select target Java thread
        |
        v
Suspend target thread briefly
        |
        v
Record lightweight sample data
(Program Counter and Stack Pointer)
        |
        v
Queue sample request
        |
        v
Resume target thread
        |
        v
Target thread continues execution
        |
        v
Target reaches next safepoint
        |
        v
JVM processes pending sample requests
        |
        v
Reconstruct stack trace using
valid safepoint metadata
        |
        v
Adjust for safepoint bias
        |
        v
Record JFR execution sample
```

#### 1. Record a sample request

When JFR decides to sample a thread, it briefly suspends the target thread.

Instead of walking the entire stack, it records lightweight information such as:

* Program Counter (PC).
* Stack Pointer (SP).

These values describe the thread's execution position when the sample was requested.

#### 2. Queue the request

The sampler places the request in an internal thread-local queue associated with the target thread.

The target thread is then allowed to resume execution.

This reduces the amount of work performed by the sampling thread.

#### 3. Process the request at a safepoint

When the target thread reaches its next safepoint, the JVM checks for pending sample requests.

It reconstructs the stack trace using valid JVM metadata.

The recorded execution position is used to adjust the result and reduce safepoint bias.

#### 4. Record the execution sample

JFR records the resulting execution sample.

Over time, these samples provide a statistical view of application execution.

### Understanding Safepoint Bias

Safepoint bias is an important concept when working with JVM profiling.

Consider two methods:

```
public void frequentlyCalledMethod() {
    for (int i = 0; i < 1_000_000; i++) {
        performCalculation();
    }
}

public void occasionallyCalledMethod() {
    performCalculation();
}
```

Suppose the first method spends a long time executing code that rarely reaches safepoints.

The second method frequently executes code that reaches safepoints.

If a profiler captures stacks only at safepoints, the second method may be sampled disproportionately often.

The resulting profile may not accurately represent where the application spends its execution time.

Cooperative sampling addresses this by retaining the execution position from the original sample request and reconstructing the stack later.

It therefore reduces the bias introduced by waiting for the next safepoint.

### Practical Usage

JFR Cooperative Sampling is an internal improvement to the JVM's profiling mechanism.

There is no new application-level API that developers need to invoke to enable it.

Existing JFR execution-time profiling workflows benefit from the Java 25 implementation.

#### 1. Start a JFR recording

Use the JVM startup option:

```
java \
  -XX:StartFlightRecording=filename=application.jfr,settings=profile,dumponexit=true \
  -jar application.jar
```

This starts a JFR recording using the built-in `profile` configuration.

The recording can capture execution-time samples and other profiling events.

#### 2. Start recording on an already-running application

JFR can also be started dynamically using the `jcmd` utility.

Find the process:

```
jcmd -l
```

Start a recording:

```
jcmd <pid> JFR.start \
  name=ApplicationProfile \
  settings=profile \
  filename=application.jfr \
  duration=5m
```

This records the application for five minutes.

#### 3. Inspect the recording

Use the JFR command-line tool:

```
jfr summary application.jfr
```

To inspect execution samples:

```
jfr print \
  --events jdk.ExecutionSample \
  application.jfr
```

The execution samples contain stack traces that can be analyzed to identify frequently sampled methods.

#### 4. Inspect safepoint latency

Java 25 introduces the `jdk.SafepointLatency` event.

It can be enabled explicitly in a JFR recording:

```
java \
  -XX:StartFlightRecording=filename=application.jfr,settings=profile,jdk.SafepointLatency#enabled=true \
  -jar application.jar
```

You can also configure it through a custom JFR settings file.

Inspect the event:

```
jfr print \
  --events jdk.SafepointLatency \
  application.jfr
```

The event helps investigate how long threads take to reach safepoints.

### Real-world Backend Use Cases

#### 1. CPU-intensive Spring Boot services

Consider a backend service where request processing involves:

* Complex validation.
* Data transformation.
* Encryption and decryption.
* Fee calculations.
* Large collection processing.

When CPU usage increases, identifying the methods responsible can be difficult using application logs alone.

JFR execution-time samples provide stack traces that help identify frequently executing methods.

Java 25's cooperative sampling improves the stability of this profiling mechanism.

#### 2. Investigating high CPU utilization

Suppose a payment service experiences increased CPU utilization after a deployment.

A JFR recording can help investigate whether the increase is related to:

* A newly introduced processing loop.
* Expensive serialization.
* Repeated object conversion.
* Excessive validation.
* Unexpected method invocation patterns.

Execution samples can be analyzed to identify the methods appearing most frequently in sampled stacks.

#### 3. Production performance diagnostics

JFR is useful for investigating performance problems in production-like environments.

Because it is integrated into the JVM, it can collect detailed diagnostic information without requiring a separate profiler agent for standard recording workflows.

JEP 518 improves the stability of the sampling mechanism, which is particularly useful when profiling applications that use advanced JVM features such as ZGC.

#### 4. Virtual-thread applications

Applications using virtual threads may have many concurrent execution paths.

JFR provides runtime visibility into thread activity and execution behavior.

Cooperative sampling improves the underlying stack-sampling implementation, although it does not itself introduce a new virtual-thread profiling API.

### Advantages

* **Improved sampling stability:** Stack reconstruction happens at safepoints where JVM metadata is valid.
* **Reduced safepoint bias:** Original execution-position information helps reconstruct samples corresponding to the requested sampling point.
* **Lower sampler overhead:** The sampler records lightweight requests instead of immediately reconstructing full stacks.
* **Better scalability:** The cooperative design supports concurrent stack sampling.
* **Improved diagnostic reliability:** Reduces reliance on risky heuristics for stack reconstruction outside safepoints.
* **Safepoint visibility:** The new `jdk.SafepointLatency` event provides additional diagnostic information.

### Limitations and Considerations

#### 1. Sampling remains statistical

JFR execution-time profiling uses sampling rather than exact measurement of every method invocation.

The resulting profile provides an estimate of where execution time is spent.

It should not be interpreted as an exact measurement of every method's execution duration.

#### 2. Samples are processed at safepoints

The target thread must reach a safepoint before pending sample requests can be processed.

A thread that takes a long time to reach a safepoint can delay sample processing.

The recorded execution position helps reduce bias, but it does not eliminate every limitation of statistical sampling.

#### 3. Not a replacement for exact method timing

Execution-time sampling is useful for identifying broad performance hotspots.

It does not provide exact entry and exit timestamps for every method invocation.

For detailed method-level timing and invocation tracing, Java 25 also introduces JFR Method Timing and Tracing through JEP 520.

#### 4. Does not eliminate all profiling overhead

JFR still needs to:

* Select threads for sampling.
* Record sample requests.
* Maintain internal queues.
* Reconstruct stack traces.
* Write events to the recording.

The new approach improves the implementation but does not make profiling completely free.

#### 5. Safepoint latency is not the same as application response latency

The `jdk.SafepointLatency` event measures the time taken for a thread to reach a safepoint.

It should not be confused with:

* REST API response time.
* Database query latency.
* End-to-end transaction latency.
* Total JVM pause duration.

Use it as a JVM diagnostic signal alongside application-level metrics.

### JFR Cooperative Sampling vs JFR Method Timing and Tracing

Java 25 includes two separate JFR enhancements that are useful for performance analysis.

| Area                | JFR Cooperative Sampling                  | JFR Method Timing and Tracing                    |
| ------------------- | ----------------------------------------- | ------------------------------------------------ |
| JEP                 | JEP 518                                   | JEP 520                                          |
| Purpose             | Improve execution-time sampling stability | Capture method timing and tracing information    |
| Technique           | Cooperative stack sampling                | Bytecode instrumentation                         |
| Data                | Statistical execution samples             | Method invocation timing and tracing events      |
| Best suited for     | Finding broad CPU hotspots                | Investigating specific method execution behavior |
| Application changes | Not required                              | Instrumentation configuration is required        |

These features complement each other.

Use execution-time sampling to identify areas that consume significant CPU time. Use method timing and tracing when more detailed information about selected methods is required.

### Java 24 vs Java 25

| Area                        | Java 24                                       | Java 25                                               |
| --------------------------- | --------------------------------------------- | ----------------------------------------------------- |
| JFR execution-time sampling | Existing asynchronous sampling implementation | Cooperative sampling implementation                   |
| Stack reconstruction        | Could rely on heuristics outside safepoints   | Reconstructs stacks at safepoints                     |
| Safepoint bias              | Existing sampling limitations                 | Reduced through execution-position adjustment         |
| Sampler workload            | More work involved in stack reconstruction    | Lightweight sample requests are queued for processing |
| Safepoint latency event     | Not introduced by JEP 518                     | `jdk.SafepointLatency`                                |
| Application source changes  | Not required                                  | Not required                                          |

### Compatibility and Migration

#### Java version compatibility

| Java version | JFR Cooperative Sampling             |
| ------------ | ------------------------------------ |
| Java 21      | Not available                        |
| Java 22      | Not available                        |
| Java 23      | Not available                        |
| Java 24      | Previous JFR sampling implementation |
| Java 25      | Cooperative sampling through JEP 518 |

#### Migration considerations

No application source-code changes are required.

For applications migrating from Java 24 to Java 25:

1. Upgrade the JDK to Java 25.
2. Continue using existing JFR recording commands.
3. Review execution-time samples from the new runtime.
4. Use `jdk.SafepointLatency` when investigating safepoint-related delays.
5. Compare profiling results and application performance under equivalent workloads.

The cooperative sampling implementation is part of the Java 25 JVM. There is no separate JVM flag required to activate JEP 518.

### Summary

JEP 518 improves the stability and scalability of JFR execution-time sampling.

Instead of reconstructing thread stacks immediately at arbitrary suspension points, Java 25 records lightweight sample requests and reconstructs the stack when the target thread reaches a safepoint.

The approach retains execution-position information to reduce safepoint bias while avoiding risky stack-walking heuristics.

For backend developers, this improves the reliability of JVM profiling when investigating CPU-intensive methods, application performance regressions, and runtime behavior.

The enhancement is automatic in Java 25 and requires no application-code changes or additional JVM flags.

### References

* [JEP 518 – JFR Cooperative Sampling](https://openjdk.org/jeps/518)
* [JEP 520 – JFR Method Timing and Tracing](https://openjdk.org/jeps/520)
* [Java 25 Release Notes](https://www.oracle.com/java/technologies/javase/25all-relnotes.html)
* [Java Flight Recorder – Oracle Documentation](https://docs.oracle.com/en/java/javase/25/jfapi/)
* [JFR Command Reference](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jfr.html)
* [What's New for JFR in JDK 25 – Inside Java](https://inside.java/2025/06/03/new-jfr-jdk25/)
