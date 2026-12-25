# AOT Command-Line Ergonomics

### Overview

**JEP:** 514 – Ahead-of-Time Command-Line Ergonomics\
**Status:** Final\
**Introduced in:** Java 25\
**Related JEP:** JEP 483 – Ahead-of-Time Class Loading & Linking

Java 24 introduced the Ahead-of-Time (AOT) Cache, allowing the JVM to reuse class loading and linking information collected during an earlier application run.

However, creating an AOT cache required developers to understand and execute separate training and cache-assembly commands.

Java 25 simplifies this workflow through **JEP 514 – AOT Command-Line Ergonomics**.

The primary improvement is that developers can create an AOT cache using a single command with:

```
-XX:AOTCacheOutput=app.aot
```

The JVM automatically performs the training and cache-assembly steps. The resulting cache can then be reused during subsequent application launches.

JEP 514 improves the usability of the AOT Cache introduced in Java 24. It does not introduce a new AOT optimization technique.

### Problem Statement

Before Java 25, creating an AOT cache involved multiple steps.

Developers had to:

1. Run the application in training mode.
2. Record application class-loading and linking information in an AOT configuration file.
3. Execute another JVM process to assemble the AOT cache.
4. Configure subsequent application launches to use the generated cache.

For example, the Java 24 workflow looked like this:

```
# Step 1: Training
java \
  -XX:AOTMode=record \
  -XX:AOTConfiguration=app.aotconfig \
  -cp app.jar \
  com.example.App

# Step 2: Cache assembly
java \
  -XX:AOTMode=create \
  -XX:AOTConfiguration=app.aotconfig \
  -XX:AOTCache=app.aot \
  -cp app.jar \
  com.example.App

# Step 3: Production execution
java \
  -XX:AOTCache=app.aot \
  -cp app.jar \
  com.example.App
```

Although this workflow was flexible, it introduced additional configuration and operational complexity.

For application teams managing multiple backend services, maintaining separate training and assembly commands could make AOT adoption less convenient.

### What's New in Java 25

Java 25 simplifies AOT cache creation by allowing the JVM to handle training and assembly through a single command.

#### 1. Single-command AOT cache creation

The new streamlined workflow uses:

```
java \
  -XX:AOTCacheOutput=app.aot \
  -cp app.jar \
  com.example.App
```

The JVM automatically:

1. Starts the application in training mode.
2. Records relevant application information.
3. Uses a temporary AOT configuration file.
4. Launches the cache-assembly process.
5. Produces the requested `app.aot` cache file.

The temporary configuration file is managed automatically, removing the need to create and maintain it manually for the common use case.

#### 2. Simplified production execution

Using the generated cache remains straightforward:

```
java \
  -XX:AOTCache=app.aot \
  -cp app.jar \
  com.example.App
```

The JVM attempts to load the AOT cache and reuse the recorded information to improve startup and warm-up performance.

#### 3. Advanced configuration remains available

JEP 514 does not remove the existing AOT configuration and mode options.

Developers can still use:

* `-XX:AOTMode`
* `-XX:AOTConfiguration`
* `-XX:AOTCacheOutput`
* `-XX:AOTCache`

These options support more advanced workflows, such as maintaining explicit configuration files or separating training and assembly operations.

### How It Works

The AOT Cache workflow consists of three logical phases.

#### Phase 1: Training

The application executes with a representative workload.

During this phase, the JVM records information about classes loaded and linked by the application.

For a backend application, the training workload should exercise important application paths, such as:

* Application startup and dependency initialization.
* REST API execution.
* Database connectivity.
* Authentication and authorization.
* Common business operations.
* Messaging and scheduled processing.

The quality of the training workload influences how useful the resulting cache will be.

#### Phase 2: Cache assembly

After the training run completes, the JVM starts another process to assemble the AOT cache.

The cache contains reusable optimization artifacts, including class-related information and heap objects.

With Java 25, this assembly process is initiated automatically when using `-XX:AOTCacheOutput`.

#### Phase 3: Production execution

The application starts with the generated cache:

```
java -XX:AOTCache=app.aot -jar application.jar
```

The JVM attempts to reuse the cached information rather than performing all relevant class-loading and linking work again.

This can reduce startup and warm-up overhead.

### Java 24 vs Java 25

| Area                   | Java 24                                  | Java 25                                                               |
| ---------------------- | ---------------------------------------- | --------------------------------------------------------------------- |
| AOT Cache              | Introduced through JEP 483               | Continues to support AOT Cache                                        |
| Training               | Explicit training command                | Can be initiated through `AOTCacheOutput`                             |
| Cache assembly         | Explicit assembly command                | Automatically initiated in the simplified workflow                    |
| Configuration file     | Explicit configuration commonly required | Temporary configuration managed automatically for the common workflow |
| Production execution   | `-XX:AOTCache`                           | `-XX:AOTCache`                                                        |
| Advanced configuration | Supported                                | Still supported                                                       |

The key difference is command-line ergonomics, not a change to the underlying AOT Cache concept.

### Practical Usage

#### 1. Creating an AOT cache for a regular Java application

Assume the application is packaged as `app.jar` and has `com.example.App` as its main class.

**Create the cache:**

```
java \
  -XX:AOTCacheOutput=app.aot \
  -cp app.jar \
  com.example.App
```

Run the application with a representative workload and allow the training process to complete normally.

**Use the cache:**

```
java \
  -XX:AOTCache=app.aot \
  -cp app.jar \
  com.example.App
```

#### 2. Spring Boot application

Spring Boot supports AOT Cache workflows with Java 25 and later.

For executable JAR applications, use the extracted application layout when following Spring Boot's documented AOT Cache workflow.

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

**Perform the training run and create the cache:**

```
java \
  -XX:AOTCacheOutput=app.aot \
  -Dspring.context.exit=onRefresh \
  -jar application.jar
```

The `spring.context.exit=onRefresh` property allows the Spring application context to close after refresh, making it useful for this training workflow.

**Start the application using the generated cache:**

```
java \
  -XX:AOTCache=app.aot \
  -jar application.jar
```

The cache must be used with the same extracted application layout and compatible runtime environment.

#### 3. Advanced workflow using an explicit configuration file

For scenarios where training and cache assembly need to be controlled independently, the explicit workflow remains available.

**Training:**

```
java \
  -XX:AOTMode=record \
  -XX:AOTConfiguration=app.aotconfig \
  -cp app.jar \
  com.example.App
```

**Cache assembly:**

```
java \
  -XX:AOTMode=create \
  -XX:AOTConfiguration=app.aotconfig \
  -XX:AOTCache=app.aot \
  -cp app.jar \
  com.example.App
```

**Production execution:**

```
java \
  -XX:AOTCache=app.aot \
  -cp app.jar \
  com.example.App
```

This approach is useful when the training workload and cache-assembly operation need to be managed as separate stages in a build or deployment pipeline.

### Real-world Backend Use Cases

#### 1. Spring Boot microservices

Backend services often initialize several components during startup:

* Spring application context.
* Dependency injection and bean initialization.
* REST controllers and request mappings.
* Database and messaging integrations.
* Security configuration.

An AOT cache can reduce some of the JVM class-loading and linking work associated with subsequent application launches.

This is particularly useful when deploying multiple Spring Boot services or frequently restarting application instances.

#### 2. Containerized deployments

Applications running in containers may benefit from improved startup and warm-up performance.

For example, a deployment platform may frequently create replacement instances during scaling or rolling deployments.

Using an AOT cache can reduce some startup overhead when the cache is compatible with the application image and runtime environment.

#### 3. CI/CD pipelines

AOT cache creation can be integrated into application packaging workflows.

A possible pipeline is:

1. Build the application.
2. Extract the application if required by its packaging workflow.
3. Execute a representative training workload.
4. Generate the AOT cache.
5. Package the application and cache together.
6. Deploy using the generated cache.

The cache should be regenerated whenever relevant application or runtime inputs change.

### Advantages

* **Simpler AOT adoption:** Cache creation requires fewer manually managed commands.
* **Reduced configuration overhead:** Temporary configuration is handled automatically for the common workflow.
* **Better startup potential:** Reusing cached class-loading and linking information can improve startup performance.
* **Easier automation:** AOT cache generation is easier to integrate into build and deployment pipelines.
* **Backward-compatible workflow options:** Advanced configuration remains available for specialized scenarios.

### Limitations and Considerations

#### 1. Representative training workload

The quality of the cache depends on the training workload.

If important application paths are not exercised during training, the resulting cache may not contain all the information that would benefit those paths.

Use realistic workloads rather than relying only on application startup.

#### 2. Cache compatibility

An AOT cache is specific to a combination of:

* Application and its classpath or module path.
* JDK release.
* Operating system.
* CPU architecture.

Recreate the cache when these relevant inputs change.

Do not assume that an AOT cache generated on one environment can be copied unchanged to every deployment environment.

#### 3. Additional resource consumption

The simplified workflow launches an additional JVM process for cache assembly.

This can require additional memory and CPU resources during cache generation.

In resource-constrained build agents or containers, plan sufficient memory for both the training and assembly operations.

#### 4. AOT Cache is not a native executable

AOT Cache does not convert a Java application into a native binary.

The application still runs on the JVM and requires a compatible Java runtime.

It should not be confused with GraalVM Native Image.

#### 5. No guaranteed performance improvement

The actual improvement depends on application characteristics, startup behavior, deployment environment, and cache compatibility.

Benchmark startup and warm-up performance before adopting the feature as a production optimization.

### Compatibility and Migration

#### Java version compatibility

<table data-header-hidden><thead><tr><th width="208"></th><th></th></tr></thead><tbody><tr><td>Java version</td><td>AOT Cache support and workflow</td></tr><tr><td>Java 21</td><td>No JEP 483 AOT Cache workflow</td></tr><tr><td>Java 22</td><td>No JEP 483 AOT Cache workflow</td></tr><tr><td>Java 23</td><td>No JEP 483 AOT Cache workflow</td></tr><tr><td>Java 24</td><td>AOT Cache introduced through JEP 483; explicit training and assembly workflow</td></tr><tr><td>Java 25</td><td>JEP 514 simplifies cache creation using <code>-XX:AOTCacheOutput</code></td></tr></tbody></table>

#### Migration considerations

No Java source-code changes are required.

For applications already using Java 24 AOT Cache:

1. Upgrade the runtime to Java 25.
2. Replace the common multi-command cache creation workflow with `-XX:AOTCacheOutput`.
3. Retain `-XX:AOTCache` for production execution.
4. Regenerate the cache for the Java 25 runtime.
5. Benchmark the resulting startup and warm-up behavior.

There is no requirement to change application business logic or introduce a new Java dependency.

### Summary

JEP 514 simplifies the AOT Cache workflow introduced in Java 24.

The primary improvement is the ability to create an AOT cache using a single command:

```
java -XX:AOTCacheOutput=app.aot ...
```

The JVM automatically handles the training and cache-assembly operations for the common workflow.

For backend applications, especially Spring Boot microservices deployed in containers, this makes AOT Cache adoption easier to automate and maintain.

JEP 514 is an operational and developer-experience improvement rather than a new JVM optimization technique.

### References

* [JEP 514 – Ahead-of-Time Command-Line Ergonomics](https://openjdk.org/jeps/514)
* [JEP 483 – Ahead-of-Time Class Loading & Linking](https://openjdk.org/jeps/483)
* [Java 25 `java` Command Documentation](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)
* [Spring Boot – AOT Cache](https://docs.spring.io/spring-boot/reference/packaging/aot-cache.html)
* [Inside.java – AOT Cache Optimizations](https://inside.java/2026/01/09/run-aot-cache/)
