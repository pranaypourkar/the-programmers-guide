# AOT Method Profiling

### Overview

**JEP:** 515 – Ahead-of-Time Method Profiling\
**Status:** Final\
**Introduced in:** Java 25\
**Related JEPs:**

* JEP 483 – Ahead-of-Time Class Loading & Linking
* JEP 514 – Ahead-of-Time Command-Line Ergonomics

Java applications typically require a warm-up period before reaching their best execution performance.

During this period, the HotSpot JVM observes application execution, collects method profiles, identifies frequently executed code, and uses the Just-In-Time (JIT) compiler to generate optimized native machine code.

Java 25 introduces **Ahead-of-Time (AOT) Method Profiling**, which moves part of this profiling work into an earlier training run.

With JEP 515, method-execution profiles collected during training can be stored in the AOT Cache and reused when the application starts again.

This allows the JIT compiler to access useful execution information earlier, identify hot methods sooner, and begin optimization without waiting to collect all initial profiles during production execution.

The feature extends the AOT Cache introduced in Java 24. It does not introduce a new Java API or require application source-code changes.

### Problem Statement

#### How JVM warm-up works

The HotSpot JVM uses profiling information to decide which methods should be optimized.

Consider a backend service with the following methods:

```
public class PaymentService {

    public PaymentResult processPayment(PaymentRequest request) {
        validate(request);
        calculateFees(request);
        return executePayment(request);
    }

    private void validate(PaymentRequest request) {
        // Validation logic
    }

    private void calculateFees(PaymentRequest request) {
        // Fee calculation
    }

    private PaymentResult executePayment(PaymentRequest request) {
        // Payment execution
        return new PaymentResult();
    }
}
```

When the application starts, the JVM does not necessarily know which methods will be executed frequently.

It initially collects execution information while the application runs.

This information helps the JIT compiler identify:

* Frequently invoked methods.
* Frequently executed loops.
* Common object types encountered at method call sites.
* Branch execution patterns.
* Other execution characteristics useful for optimization.

Based on this information, the JIT compiler can generate optimized native code for frequently executed methods.

#### The warm-up problem

This process creates a performance gap between a newly started application and an application that has already been running for some time.

During the initial execution period:

1. Methods execute using interpreted or less-optimized compiled code.
2. The JVM collects execution profiles.
3. Frequently executed methods become candidates for further optimization.
4. The JIT compiler generates optimized native code.
5. Application performance improves as optimized code becomes available.

For long-running services, this warm-up overhead may be relatively small compared with the overall application lifetime.

However, it can be significant for:

* Short-lived workloads.
* Serverless applications.
* Frequently restarted microservices.
* Batch processing applications.
* Applications that scale out by creating new instances.

JEP 515 addresses this problem by making execution profiles available from a previous training run.

### What's New in Java 25

#### 1. Method profiles are stored in the AOT Cache

Before Java 25, the AOT Cache introduced by JEP 483 primarily stored information related to class loading, linking, and heap objects.

Java 25 extends the AOT Cache to include method-execution profiles.

These profiles contain information collected while the application executes during its training run.

Examples of profiling information include:

| Profile information      | Purpose                                        |
| ------------------------ | ---------------------------------------------- |
| Method invocation counts | Identifies frequently invoked methods          |
| Loop execution counts    | Helps identify frequently executed loops       |
| Type profiles            | Records object types encountered at call sites |
| Branch profiles          | Records branch execution patterns              |

This information gives the JIT compiler a useful starting point when the application starts again.

#### 2. JIT compilation can begin earlier

During a normal JVM startup, the JIT compiler must wait until sufficient profiling information becomes available.

With AOT Method Profiling, previously collected profiles are available when the JVM starts.

The JIT compiler can therefore begin optimizing methods earlier.

The feature helps reduce the time required to reach steady-state performance.

#### 3. Existing AOT Cache workflow is reused

AOT Method Profiling does not introduce a separate command or additional application configuration.

It extends the existing AOT Cache workflow.

The same commands introduced through JEP 483 and simplified through JEP 514 are used:

```
# Training run and AOT cache creation
java \
  -XX:AOTCacheOutput=app.aot \
  -cp app.jar \
  com.example.App

# Production execution
java \
  -XX:AOTCache=app.aot \
  -cp app.jar \
  com.example.App
```

The generated cache can contain both class-related information and method profiles.

### How It Works

AOT Method Profiling builds on the existing three-phase AOT Cache workflow.

#### Phase 1: Training

The application executes with a representative workload.

During this execution, the JVM collects:

* Class-loading and linking information.
* Heap information relevant to the AOT Cache.
* Method-execution profiles.

For example, a training workload for a payment service could execute:

* Payment validation.
* Payment processing.
* Fee calculation.
* Transaction history retrieval.
* Account balance inquiry.

The JVM records execution characteristics that help identify frequently executed methods and common execution patterns.

#### Phase 2: AOT Cache creation

After the training run completes, the JVM creates the AOT Cache.

The cache includes the collected method profiles alongside the other supported AOT artifacts.

With Java 25, this can be performed through the simplified command:

```
java -XX:AOTCacheOutput=app.aot \
  -cp app.jar \
  com.example.App
```

The JVM performs the training and cache-assembly operations.

#### Phase 3: Production execution

The application starts using the generated cache:

```
java -XX:AOTCache=app.aot \
  -cp app.jar \
  com.example.App
```

During startup:

1. The JVM loads compatible cached information.
2. Previously collected method profiles become available.
3. The JIT compiler can use those profiles to identify optimization opportunities earlier.
4. Optimized native code can be generated sooner.
5. The application continues collecting runtime profiles and adapting to actual production behavior.

The final point is important: cached profiles do not disable normal runtime profiling or prevent further optimization.

### AOT Method Profiling vs Traditional JIT Profiling

| Area                 | Traditional JIT profiling                | AOT Method Profiling                                            |
| -------------------- | ---------------------------------------- | --------------------------------------------------------------- |
| Profile collection   | During the current application execution | During an earlier training run                                  |
| Profile availability | Builds up after application startup      | Available from the AOT Cache at startup                         |
| JIT optimization     | Depends on profiles collected at runtime | Can begin using previously collected profiles earlier           |
| Runtime profiling    | Supported                                | Continues normally                                              |
| Application changes  | No special training requirement          | Requires a representative training workload for useful profiles |
| Configuration        | Standard JVM execution                   | Requires AOT Cache generation and reuse                         |

AOT Method Profiling complements the existing JIT compiler rather than replacing it.

### Practical Usage

#### 1. Regular Java application

Assume the application is packaged as `app.jar`.

**Create the AOT Cache:**

```
java \
  -XX:AOTCacheOutput=app.aot \
  -cp app.jar \
  com.example.App
```

During this training run, execute a representative workload.

For example:

```
Application startup
    |
    v
Execute payment APIs
    |
    v
Execute account inquiry APIs
    |
    v
Execute transaction history APIs
    |
    v
Exercise common business operations
    |
    v
Application shutdown
    |
    v
AOT Cache generated
```

**Start the application using the cache:**

```
java \
  -XX:AOTCache=app.aot \
  -cp app.jar \
  com.example.App
```

No additional application-level profiling code is required.

#### 2. Spring Boot microservice

Spring Boot supports AOT Cache workflows with Java 25 and later.

For executable JAR applications, use the extracted application layout.

**Extract the application:**

```
java -Djarmode=tools \
  -jar application.jar \
  extract \
  --destination application
```

**Navigate to the extracted application:**

```
cd application
```

**Create the AOT Cache:**

```
java \
  -XX:AOTCacheOutput=app.aot \
  -jar application.jar
```

For AOT Method Profiling, the training run should exercise a production-like workload.

For example:

* Execute representative REST API requests.
* Exercise common service-layer operations.
* Trigger database and messaging integrations.
* Execute frequently used business flows.

Avoid relying only on application startup if the objective is to capture useful method-execution profiles.

**Start the application using the cache:**

```
java \
  -XX:AOTCache=app.aot \
  -jar application.jar
```

The cache must be used with the compatible extracted application layout and runtime environment.

### Important Considerations for Training Workloads

The quality of the training workload directly influences the usefulness of cached profiles.

#### 1. Exercise important business flows

A training run that only initializes the Spring application context may capture startup-related execution patterns but miss important business methods.

For example, a payment service should exercise its common payment operations if those methods are expected to be important in production.

#### 2. Use realistic request distributions

Suppose a service supports three API categories:

| API category        | Production traffic distribution |
| ------------------- | ------------------------------- |
| Account inquiry     | 60%                             |
| Transaction history | 30%                             |
| Payment processing  | 10%                             |

A training workload should ideally reflect the expected production usage rather than executing all three operations equally.

This helps the JVM collect profiles that better represent actual application behavior.

#### 3. Keep training and production environments compatible

The generated cache is associated with a specific application and runtime environment.

Changes to the application, JDK, operating system, or CPU architecture may require cache regeneration.

#### 4. Avoid training-only execution patterns

If the training workload behaves very differently from production, the collected profiles may be less useful.

For example, exercising an unusual administrative API thousands of times during training may make its execution profile unrepresentative of normal production traffic.

### Real-world Backend Use Cases

#### 1. Frequently restarted microservices

In containerized environments, application instances may restart because of:

* Rolling deployments.
* Container replacement.
* Horizontal scaling.
* Node maintenance.
* Application updates.

Each new JVM instance normally needs to collect its own runtime profiles.

AOT Method Profiling allows compatible instances to reuse previously collected profiles, reducing the amount of profiling work required during their initial execution.

#### 2. Serverless applications

Serverless workloads often have relatively short execution lifetimes.

If an application spends a significant portion of its lifetime warming up, reducing that period can improve overall efficiency.

AOT Method Profiling can help the JIT compiler begin optimization earlier.

#### 3. Batch processing applications

Batch applications may execute a predictable set of operations whenever a job starts.

For example:

* Read transaction records.
* Validate records.
* Calculate balances.
* Generate reports.
* Persist processing results.

A representative training workload can capture the execution patterns of these operations and make them available for subsequent runs.

#### 4. High-traffic backend services

Services with predictable traffic patterns may benefit from pre-collected profiles.

For example, a banking backend service may repeatedly execute account inquiry, transaction retrieval, and payment operations.

If the training workload represents these common operations accurately, the JVM can use the cached profiles to start optimizing important methods earlier.

### Advantages

* **Reduced warm-up time:** Previously collected profiles allow the JIT compiler to begin optimization earlier.
* **Better startup performance potential:** The JVM can use execution information available from the AOT Cache.
* **No application code changes:** Existing Java applications, libraries, and frameworks do not need special profiling code.
* **Works with existing AOT Cache:** Reuses the workflow introduced by JEP 483 and simplified by JEP 514.
* **Runtime adaptability:** The JVM continues collecting profiles and optimizing code during production execution.
* **Useful for short-lived workloads:** Can reduce the impact of warm-up on applications that frequently restart.

### Limitations and Considerations

#### 1. Training workload quality

Cached profiles are only as representative as the workload used to generate them.

If the training run does not exercise important application paths, those paths may still require runtime profiling.

#### 2. Production behavior can differ

Production traffic may change over time.

For example, a service that primarily handles account inquiries during training may receive significantly more payment requests in production.

The JVM continues profiling and optimizing at runtime, but cached profiles may not accurately represent the new workload initially.

#### 3. No guarantee of immediate peak performance

AOT Method Profiling allows the JIT compiler to start with useful profiling information earlier.

It does not mean every method is compiled into fully optimized native code before the application starts.

JIT compilation still requires CPU resources and may happen progressively while the application executes.

#### 4. Cache compatibility

The AOT Cache is specific to a combination of:

* Application and its classpath or module path.
* JDK release.
* Operating system.
* CPU architecture.

Recreate the cache when relevant inputs change.

#### 5. Additional training and cache-generation effort

A representative training workload must be prepared and executed.

For applications with complex workflows, generating a useful cache may require additional CI/CD or performance-testing effort.

#### 6. Benchmark before adoption

The actual benefit depends on application behavior, training quality, JVM configuration, and deployment environment.

Measure startup time, warm-up behavior, and throughput before and after enabling the AOT Cache.

### Monitoring and Performance Validation

AOT Method Profiling does not introduce a dedicated application-level API for controlling method profiles.

Performance should be evaluated using JVM and application-level measurements.

Useful measurements include:

| Metric            | Purpose                                                           |
| ----------------- | ----------------------------------------------------------------- |
| JVM startup time  | Measures time required to start the application                   |
| Time to readiness | Measures time until the service can accept requests               |
| Warm-up duration  | Measures time until performance stabilizes                        |
| Request latency   | Compares response times during initial execution                  |
| Throughput        | Measures request-processing capacity                              |
| CPU utilization   | Helps identify JIT compilation and application execution overhead |

For example, compare two executions:

**Without AOT Cache:**

```
java -jar application.jar
```

**With AOT Cache:**

```
java -XX:AOTCache=app.aot \
  -jar application.jar
```

Use the same application build, runtime environment, and representative workload for both tests.

For more detailed analysis, use Java Flight Recorder (JFR) and application performance monitoring to understand startup, compilation, and request-processing behavior.

### Java 24 vs Java 25

| Area                                   | Java 24                                         | Java 25                                      |
| -------------------------------------- | ----------------------------------------------- | -------------------------------------------- |
| AOT Cache                              | Introduced through JEP 483                      | Extended with method profiles                |
| Class loading and linking information  | Supported                                       | Supported                                    |
| Method-execution profiles in AOT Cache | Not supported by JEP 483                        | Supported through JEP 515                    |
| JIT warm-up                            | Primarily depends on runtime profile collection | Can reuse profiles collected during training |
| Cache creation                         | Explicit training and assembly workflow         | Simplified through JEP 514                   |
| Application source changes             | Not required                                    | Not required                                 |

### Compatibility and Migration

#### Java version compatibility

| Java version | AOT Method Profiling                                      |
| ------------ | --------------------------------------------------------- |
| Java 21      | Not available                                             |
| Java 22      | Not available                                             |
| Java 23      | Not available                                             |
| Java 24      | AOT Cache available, but without JEP 515 method profiling |
| Java 25      | AOT Cache supports method-execution profiles              |

#### Migration considerations

No application source-code migration is required.

For an application moving from Java 24 to Java 25:

1. Upgrade the runtime to Java 25.
2. Regenerate the AOT Cache using the Java 25 runtime.
3. Use a representative training workload that exercises important business operations.
4. Deploy the generated cache alongside the application.
5. Start the application using `-XX:AOTCache`.
6. Benchmark startup, warm-up, latency, and throughput.

Existing Java 24 AOT caches should not be assumed to provide Java 25 method-profiling benefits. Generate a new cache using the target runtime.

### Summary

JEP 515 extends the AOT Cache to store method-execution profiles collected during an earlier application run.

This allows the HotSpot JIT compiler to access useful execution information immediately at startup and begin optimizing important methods earlier.

For backend applications, especially frequently restarted Spring Boot microservices and short-lived workloads, this can reduce the time required to reach steady-state performance.

The main requirement is a representative training workload that reflects actual production behavior.

JEP 515 complements AOT Class Loading and Linking rather than replacing the JIT compiler or runtime profiling.

### References

* [JEP 515 – Ahead-of-Time Method Profiling](https://openjdk.org/jeps/515)
* [JEP 483 – Ahead-of-Time Class Loading & Linking](https://openjdk.org/jeps/483)
* [JEP 514 – Ahead-of-Time Command-Line Ergonomics](https://openjdk.org/jeps/514)
* [Java 25 Release Notes](https://www.oracle.com/java/technologies/javase/25all-relnotes.html)
* [Spring Boot – AOT Cache](https://docs.spring.io/spring-boot/reference/packaging/aot-cache.html)
* [Spring Framework – AOT Cache](https://docs.spring.io/spring-framework/reference/integration/aot-cache.html)
