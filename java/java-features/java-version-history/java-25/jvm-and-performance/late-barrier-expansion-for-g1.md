# Late Barrier Expansion for G1

| Property           | Details                                                                 |
| ------------------ | ----------------------------------------------------------------------- |
| JEP                | [JEP 475 – Late Barrier Expansion for G1](https://openjdk.org/jeps/475) |
| Introduced         | Java 24                                                                 |
| Status             | Final                                                                   |
| Category           | JVM and Performance                                                     |
| Related technology | G1 Garbage Collector, C2 JIT Compiler                                   |

### 1. Overview

Java 24 introduced **Late Barrier Expansion for G1**, an internal JVM optimization that simplifies how G1 garbage collection barriers are handled during JIT compilation.

G1 uses memory-access barriers to maintain the information required for garbage collection. These barriers are represented and processed by the JIT compiler when it generates machine code for application methods.

Before this enhancement, G1 barriers were expanded relatively early in the C2 compilation pipeline.

Java 24 moves this expansion to a later stage of compilation.

The change allows the compiler to perform more optimization work before expanding barriers into their lower-level instruction sequences.

The primary benefits include:

* Reduced C2 compilation overhead.
* Reduced JVM memory usage associated with compilation.
* Improved startup and warmup behavior in relevant workloads.
* A simpler and more maintainable G1 barrier implementation.

This is an internal JVM enhancement. Developers do not need to change application code or configure a new garbage collection option.

### 2. Problem Statement

#### 2.1 What Are GC Barriers?

Garbage collectors need to track certain memory-access operations performed by application threads.

For example, when an application updates an object reference, the garbage collector may need to record information about that reference.

Consider:

```
public class Account {

    private Customer customer;

    public void updateCustomer(Customer customer) {
        this.customer = customer;
    }
}
```

The assignment:

```
this.customer = customer;
```

updates an object reference in the heap.

G1 uses barrier mechanisms around relevant memory operations to maintain information needed by its garbage collection algorithms.

These barriers are not ordinary application-level method calls. They are implemented internally by the JVM and integrated into generated machine code.

#### 2.2 The Previous Compilation Approach

The C2 compiler is HotSpot's optimizing JIT compiler.

It transforms frequently executed Java methods into optimized machine code.

Before Java 24, G1 barriers were expanded relatively early in the C2 compilation pipeline.

This meant that the compiler had to process the expanded barrier instructions during subsequent compilation stages.

The problem was that these expanded instruction sequences introduced additional complexity into the compiler's intermediate representation.

That could increase:

* Compiler optimization workload.
* Compilation time.
* Temporary memory consumption during compilation.

For applications that compile many methods during startup and warmup, this overhead can be relevant.

### 3. What Changed in Java 24?

Java 24 introduced JEP 475, which moves G1 barrier expansion from an early stage to a later stage of the C2 compilation pipeline.

#### Before Java 24

```
       Java Method
            |
            v
       C2 Compiler
            |
            v
    Expand G1 Barriers
            |
            v
    Compiler Optimizations
            |
            v
      Machine Code
```

#### Java 24 and Later

```
       Java Method
            |
            v
       C2 Compiler
            |
            v
    Compiler Optimizations
            |
            v
    Expand G1 Barriers
            |
            v
      Machine Code
```

The diagrams are conceptual representations of the change, not a complete description of every C2 compilation phase.

#### Key Difference

| Area                    | Before Java 24                                              | Java 24 onward                                              |
| ----------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| Barrier expansion       | Earlier in C2 compilation                                   | Later in C2 compilation                                     |
| Compiler representation | Expanded barriers processed during more optimization stages | Barriers remain in a higher-level representation for longer |
| Compilation overhead    | More work associated with early expansion                   | Reduced compilation overhead                                |
| JVM memory usage        | Higher compilation-related overhead in affected cases       | Reduced compilation-related memory usage                    |
| Application code        | No changes required                                         | No changes required                                         |

The objective is to keep the compiler representation simpler for as long as possible and perform barrier expansion closer to machine-code generation.

### 4. How It Works

#### 4.1 G1 Garbage Collection Barriers

G1 uses barriers to maintain information needed by its garbage collection algorithms.

Examples include:

* Write barriers that help maintain remembered-set information.
* Pre-write barriers associated with concurrent marking.

These mechanisms help G1 track references and maintain the correctness of its collection process while application threads continue executing.

#### 4.2 C2 JIT Compilation

When a Java method becomes sufficiently hot, the JVM may compile it using C2.

The compiler performs several optimization operations before producing machine code.

Examples include:

* Inlining.
* Dead-code elimination.
* Loop optimizations.
* Register allocation.
* Instruction selection.

G1 barriers are part of the compiler's handling of memory operations.

#### 4.3 Late Barrier Expansion

With JEP 475, G1 barriers remain in a higher-level representation during more of the C2 compilation process.

Their expansion is deferred until later.

This has two important effects:

1. Earlier compiler optimization stages do not need to process the fully expanded barrier instruction sequences.
2. The compiler can generate the lower-level barrier instructions closer to final machine-code generation.

This reduces unnecessary work in the C2 compilation pipeline.

#### 4.4 Why Does This Matter?

Consider a Spring Boot application with hundreds of service classes.

During startup and warmup:

* Classes are loaded and initialized.
* Methods are executed.
* Frequently executed methods become candidates for JIT compilation.
* C2 compiles hot methods into optimized machine code.

If each compilation requires additional processing of expanded GC barriers, the overhead can accumulate across many methods.

Reducing this work can improve JVM compilation efficiency.

### 5. Practical Backend Use Cases

This enhancement is most relevant to applications where C2 compilation activity contributes noticeably to startup and warmup overhead.

#### 5.1 Spring Boot Microservices

Consider a Spring Boot service containing:

* REST controllers.
* Service-layer implementations.
* Repository integrations.
* Payment processing logic.
* Mapping and validation components.

During startup and initial traffic, the JVM loads classes and compiles frequently executed methods.

Reducing C2 compilation overhead can help the JVM reach its optimized execution state more efficiently.

#### 5.2 High-Throughput Transaction Processing

Transaction-processing services often execute the same methods repeatedly.

Examples include:

* Payment validation.
* Account balance calculations.
* Transaction mapping.
* Limit checking.
* Database response processing.

These methods may become hot and be compiled by C2.

The enhancement reduces some of the overhead involved in compiling such methods.

#### 5.3 Containerized Microservices

Applications deployed in containers may experience frequent startup and warmup cycles due to:

* Deployment rollouts.
* Horizontal scaling.
* Pod replacement.
* Autoscaling.
* Application restarts.

Reducing compilation overhead can be beneficial in environments where JVM startup and warmup contribute to service readiness.

However, this JEP is not a complete startup optimization solution. Class loading, dependency initialization, framework startup, and external connections can remain dominant costs.

### 6. Advantages

#### 6.1 Reduced C2 Compilation Overhead

Deferring barrier expansion reduces the amount of work required in earlier C2 compilation stages.

#### 6.2 Improved Startup and Warmup

The reduction in compilation overhead can help applications reach optimized execution more efficiently.

This is particularly relevant to applications that trigger substantial JIT compilation during startup and initial traffic.

#### 6.3 Reduced Compilation Memory Usage

Simplifying intermediate compiler representations can reduce temporary memory consumption associated with C2 compilation.

#### 6.4 Simpler JVM Implementation

The change simplifies G1 barrier handling within the C2 compiler and improves the maintainability of the implementation.

### 7. Limitations and Considerations

#### 7.1 G1-Specific Enhancement

JEP 475 specifically addresses G1 garbage collection barriers.

It should not be interpreted as a general optimization to every garbage collector.

#### 7.2 C2 Compilation Focus

The change concerns the C2 JIT compilation pipeline.

It does not directly optimize:

* Application algorithms.
* Database queries.
* HTTP communication.
* Serialization logic.
* Business-layer execution.

#### 7.3 No Guaranteed Application-Level Speedup

Reduced compilation overhead does not guarantee a measurable improvement in every application's response time or throughput.

The impact depends on how much the application relies on C2 compilation during its execution lifecycle.

#### 7.4 Not a Replacement for GC Tuning

This enhancement does not eliminate the need to monitor garbage collection behavior.

Heap sizing, allocation rates, object lifetimes, and pause-time requirements remain important.

### 8. Configuration and Monitoring

#### 8.1 No Additional JVM Flags

There is no dedicated JVM option to enable late barrier expansion.

The enhancement is included automatically when running a Java 24 or later JVM with G1.

G1 is the default collector on typical server-class configurations.

You can explicitly select it using:

```
java -XX:+UseG1GC -jar application.jar
```

#### 8.2 Garbage Collection Logging

To observe G1 garbage collection activity:

```
java \
  -XX:+UseG1GC \
  -Xlog:gc*,safepoint:file=gc.log:time,uptime,level,tags \
  -jar application.jar
```

These logs help analyze garbage collection activity and pause behavior.

However, they do not directly report the performance benefit of late barrier expansion.

#### 8.3 Monitor JVM Compilation

To investigate JIT compilation activity, use:

```
java \
  -XX:+UseG1GC \
  -XX:+UnlockDiagnosticVMOptions \
  -XX:+PrintCompilation \
  -jar application.jar
```

For more detailed compiler diagnostics, use JFR or appropriate JVM diagnostic tooling.

When evaluating the enhancement, compare:

| Metric                     | Purpose                                                   |
| -------------------------- | --------------------------------------------------------- |
| JVM startup time           | Measure time until the application starts.                |
| Application readiness time | Measure time until the service can accept requests.       |
| JIT compilation activity   | Understand compilation volume and timing.                 |
| Warmup duration            | Measure time until performance stabilizes.                |
| CPU utilization            | Identify compilation-related CPU overhead.                |
| JVM memory usage           | Observe memory consumption during startup and warmup.     |
| Request latency            | Compare application performance under equivalent traffic. |

Use equivalent hardware, container limits, application workloads, and JVM settings when comparing Java versions.

### 9. Compatibility and Migration

#### Java 21 to Java 25

This enhancement was introduced in Java 24.

| Area                     | Java 21                      | Java 25                                        |
| ------------------------ | ---------------------------- | ---------------------------------------------- |
| G1 barrier expansion     | Earlier C2 compilation stage | Later C2 compilation stage                     |
| C2 compilation overhead  | Previous implementation      | Reduced overhead in affected compilation paths |
| Application code changes | Not applicable               | Not required                                   |
| JVM configuration        | Standard G1 configuration    | Standard G1 configuration                      |
| Preview flags            | Not required                 | Not required                                   |

#### Application Code Changes

No changes are required in:

* Java source code.
* Spring Boot configuration.
* Maven dependencies.
* Garbage collection application-level integration.

#### Migration Recommendation

For applications upgrading from Java 21 to Java 25, this improvement is automatically available when using G1.

No special migration steps are necessary.

### 10. Summary

Late Barrier Expansion for G1 is an internal JVM optimization introduced in Java 24.

It moves G1 garbage collection barrier expansion to a later stage of the C2 JIT compilation pipeline.

This reduces compilation overhead and memory usage associated with compiler processing, with potential benefits for JVM startup and warmup.

For backend applications running on Java 25, the enhancement is available automatically when using G1.

The key takeaway is that **Java 24 improved how the JVM compiles G1 barrier operations, rather than changing how developers write Java code or configure garbage collection.**

### 11. References

* [JEP 475 – Late Barrier Expansion for G1](https://openjdk.org/jeps/475)
* [JDK 24 Release Notes](https://www.oracle.com/java/technologies/javase/24all-relnotes.html)
* [Performance Improvements in JDK 24 – Inside Java](https://inside.java/2025/03/19/performance-improvements-in-jdk24/)
* [Java 25 – Garbage-First (G1) Garbage Collector](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-g1-garbage-collector1.html)
* [Java 25 – Garbage Collection Tuning](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-garbage-collector-tuning.html)
