# Ahead-of-Time Class Loading & Linking

<table data-header-hidden><thead><tr><th width="225.5"></th><th></th></tr></thead><tbody><tr><td>Property</td><td>Details</td></tr><tr><td>JEP</td><td><a href="https://openjdk.org/jeps/483">JEP 483 – Ahead-of-Time Class Loading &#x26; Linking</a></td></tr><tr><td>Introduced</td><td>Java 24</td></tr><tr><td>Status</td><td>Final</td></tr><tr><td>Category</td><td>JVM and Performance</td></tr><tr><td>Related technology</td><td>Class Data Sharing (CDS), AOT Cache</td></tr><tr><td>Related JEP</td><td>JEP 515 – Ahead-of-Time Method Profiling (Java 25)</td></tr></tbody></table>

### 1. Overview

Java 24 introduced **Ahead-of-Time (AOT) Class Loading and Linking** to improve Java application startup performance.

Traditionally, when a JVM starts an application, it needs to perform several operations before the application can execute:

* Locate application and library classes.
* Load class definitions.
* Verify class bytecode.
* Prepare classes.
* Resolve symbolic references.
* Link classes with their dependencies.
* Initialize classes when required.

These operations consume time during application startup.

For large applications, particularly Spring Boot services with many dependencies, class loading and linking can contribute significantly to startup time.

AOT Class Loading and Linking addresses this by allowing the JVM to record class loading and linking information during an earlier execution and reuse the prepared information in subsequent executions.

Java 24 introduced the **AOT Cache**, which stores prepared artifacts for reuse.

The primary objectives are:

* Reduce JVM startup time.
* Reduce repeated class loading and linking work.
* Improve deployment efficiency.
* Establish a foundation for future JVM startup and warmup optimizations.

### 2. Problem Statement

#### 2.1 Traditional JVM Startup

Consider a Spring Boot application containing:

* Spring Framework.
* Spring Security.
* Spring Data.
* Hibernate.
* Jackson.
* Logging libraries.
* Application-specific services.

When the application starts, the JVM needs to load and link a large number of classes.

For example:

```
@SpringBootApplication
public class BankingApplication {

    public static void main(String[] args) {
        SpringApplication.run(BankingApplication.class, args);
    }
}
```

Before the application becomes ready, the JVM and Spring Framework perform several initialization activities.

The JVM loads classes required by the application, while Spring additionally performs component scanning, bean creation, dependency injection, and application context initialization.

These operations happen again when a new JVM process starts.

#### 2.2 Repeated Startup Work

Consider a service deployed using Kubernetes.

The same application may start repeatedly because of:

* Deployment rollouts.
* Pod replacement.
* Horizontal scaling.
* Container restarts.
* Node maintenance.

Although the application and its dependencies may remain unchanged, the JVM repeats much of the class loading and linking work for every new process.

This introduces avoidable startup overhead.

**The challenge:** Reuse class loading and linking work from a previous execution without requiring developers to manually prepare every class.

### 3. What Changed in Java 24?

Java 24 introduced an AOT Cache that allows the JVM to reuse prepared application classes and related information.

The feature uses three main phases:

1. Training
2. Assembly
3. Production

#### 3.1 Training Phase

The application is executed in a training environment.

During this execution, the JVM observes which classes are loaded and gathers information required to prepare an AOT Cache.

The training run should represent the application's expected startup behavior.

The JVM records the information in an AOT configuration file.

#### 3.2 Assembly Phase

The JVM uses the recorded configuration to create an AOT Cache.

The cache contains prepared artifacts, including classes and heap objects.

#### 3.3 Production Phase

The application is started using the generated AOT Cache.

The JVM can reuse the prepared information instead of repeating all the corresponding work.

#### Overall Workflow

```
             Training Run
                  |
                  v
          Execute Application
                  |
                  v
       Record Loaded and Linked
             Class Data
                  |
                  v
          AOT Configuration
                  |
                  v
             Assembly
                  |
                  v
             AOT Cache
                  |
                  v
          Production Startup
                  |
                  v
       Reuse Prepared Class Data
                  |
                  v
        Reduced Startup Overhead
```

### 4. How It Works

#### 4.1 Traditional Class Loading

In a traditional startup, the JVM performs class loading and linking as the application requires classes.

A simplified lifecycle looks like this:

```
Application Startup
        |
        v
Class Loading
        |
        v
Bytecode Verification
        |
        v
Class Preparation
        |
        v
Class Linking
        |
        v
Class Initialization
        |
        v
Application Execution
```

Not every class is initialized immediately after loading. Class initialization happens when required by the JVM's initialization rules.

#### 4.2 AOT Class Loading and Linking

With AOT Cache, the JVM can reuse class information prepared during an earlier execution.

```
Previous Execution
        |
        v
Class Loading and Linking
        |
        v
Record Class Information
        |
        v
Generate AOT Cache
        |
        v
-----------------------------
        |
        v
New JVM Process
        |
        v
Load AOT Cache
        |
        v
Reuse Prepared Class Data
        |
        v
Application Startup
```

This reduces repeated work during subsequent executions.

#### 4.3 Relationship with Class Data Sharing (CDS)

AOT Cache builds on the ideas behind Class Data Sharing (CDS).

CDS allows the JVM to share class metadata through an archive, reducing class loading overhead and memory consumption.

AOT Cache extends this approach by supporting prepared class loading and linking information, including heap objects.

| Area              | Traditional CDS                           | AOT Cache                                    |
| ----------------- | ----------------------------------------- | -------------------------------------------- |
| Main purpose      | Share class metadata                      | Reuse prepared class and linking information |
| Class data        | Supported                                 | Supported                                    |
| Heap objects      | Not the same general AOT Cache capability | Supported                                    |
| Training workflow | CDS archive generation                    | AOT recording and assembly                   |
| JVM option        | `-XX:SharedArchiveFile`                   | `-XX:AOTCache`                               |
| Introduced        | Earlier JDK releases                      | Java 24                                      |

AOT Cache is the recommended direction for applications running on Java 24 and later when its compatibility requirements are satisfied.

### 5. Practical Backend Use Cases

#### 5.1 Spring Boot Microservices

Consider a banking application built using Spring Boot.

It may contain hundreds of application and framework classes.

During startup, the JVM needs to load and link the classes required by:

* Spring Boot auto-configuration.
* Spring Security.
* REST controllers.
* Service and repository layers.
* Hibernate and database integration.
* JSON serialization.
* Logging infrastructure.

An AOT Cache can reuse prepared JVM class information across application restarts.

This is especially useful when the same application artifact is started repeatedly.

#### 5.2 Kubernetes Deployments

Consider a microservice deployed with multiple replicas.

During a rolling deployment, Kubernetes gradually replaces existing pods with new ones.

Each new pod starts a new JVM process.

With an appropriately prepared AOT Cache, each new process can reuse the cached information.

Potential benefits include:

* Reduced JVM startup overhead.
* Faster service initialization.
* Improved deployment efficiency.
* Better scaling behavior for startup-sensitive workloads.

The actual improvement depends on how much of the startup workload is covered by the cache.

#### 5.3 Autoscaling Applications

Applications that scale based on request volume may frequently create new instances.

For example:

```
Incoming Traffic
       |
       v
   Autoscaling
       |
       v
  New Pod Created
       |
       v
  JVM Startup
       |
       v
 Spring Boot Initialization
       |
       v
 Application Ready
```

AOT Cache can reduce the JVM-related portion of startup time for newly created instances.

#### 5.4 Containerized Backend Applications

Containerized applications often use immutable application artifacts.

This makes them suitable candidates for generating an AOT Cache during the build or packaging process.

The generated cache can be included in the deployment artifact, provided the target runtime environment is compatible.

### 6. Creating and Using an AOT Cache

The following examples use Java 25 and a Spring Boot executable JAR.

AOT Cache creation involves a training run, an assembly step, and a production run.

#### 6.1 Prepare the Application

For Spring Boot applications, extracting the executable JAR is recommended when preparing the cache.

```
java -Djarmode=tools \
     -jar application.jar \
     extract \
     --destination application
```

Move into the extracted application directory:

```
cd application
```

This provides a consistent application layout for training and production.

#### 6.2 Training Phase

Execute the application in recording mode:

```
java \
  -XX:AOTMode=record \
  -XX:AOTConfiguration=app.aotconf \
  -Dspring.context.exit=onRefresh \
  -jar application.jar
```

The JVM records class loading and linking information into:

```
app.aotconf
```

The Spring Boot property:

```
-Dspring.context.exit=onRefresh
```

allows the application to exit after the application context has been refreshed.

This is useful when the goal is to capture startup-related classes.

For applications with more complex startup behavior, use a representative training workflow rather than relying exclusively on context refresh.

#### 6.3 Assembly Phase

Use the generated configuration to create the AOT Cache:

```
java \
  -XX:AOTMode=create \
  -XX:AOTConfiguration=app.aotconf \
  -XX:AOTCache=app.aot \
  -jar application.jar
```

The resulting file is:

```
app.aot
```

The intermediate configuration file can be removed after successful cache creation if it is no longer needed.

#### 6.4 Production Phase

Start the application using the generated cache:

```
java \
  -XX:AOTCache=app.aot \
  -jar application.jar
```

The JVM attempts to load and reuse the prepared information from the cache.

If the cache is incompatible or cannot be loaded in the default automatic mode, the JVM can continue without using it.

#### 6.5 Simplified Spring Boot Workflow

Spring Boot also documents a simplified workflow using `-XX:AOTCacheOutput`:

```
# Generate AOT cache
java \
  -XX:AOTCacheOutput=app.aot \
  -Dspring.context.exit=onRefresh \
  -jar application.jar
```

```
# Use AOT cache
java \
  -XX:AOTCache=app.aot \
  -jar application.jar
```

This uses the JVM's automatic AOT mode to record the application and create the cache.

Refer to the [Spring Framework AOT Cache documentation](https://docs.spring.io/spring-framework/reference/integration/aot-cache.html) for framework-specific packaging and training recommendations.

### 7. AOT Cache Compatibility Requirements

An AOT Cache is not a universal cache that can be reused across arbitrary application deployments.

It is specific to several characteristics of the application and runtime.

#### 7.1 Application Compatibility

The cache is associated with the application as represented by its classpath, JAR configuration, or module path.

Changes to application dependencies or classpath configuration can make the cache incompatible or reduce its effectiveness.

#### 7.2 JDK Compatibility

An AOT Cache is specific to a particular JDK release.

A cache created using Java 24 should not be assumed to work with Java 25.

Regenerate the cache when upgrading the JDK.

#### 7.3 Operating System and CPU Architecture

The cache is specific to the operating system and CPU architecture.

For example, do not assume that a cache generated on an ARM64 machine can be reused on an x86-64 production environment.

Generate separate caches for different target environments.

#### 7.4 Consistent Training and Production Environments

The training and production runs should use compatible:

* Application binaries.
* Dependency versions.
* Classpath configuration.
* JVM versions.
* JVM options.
* Runtime environment.

A mismatch can prevent the JVM from using the cache.

#### Compatibility Summary

| Change                     | Action                               |
| -------------------------- | ------------------------------------ |
| Application JAR updated    | Regenerate cache                     |
| Dependency version changed | Regenerate cache                     |
| JDK version changed        | Regenerate cache                     |
| OS changed                 | Regenerate cache                     |
| CPU architecture changed   | Regenerate cache                     |
| Classpath order changed    | Validate and regenerate if necessary |
| JVM options changed        | Validate cache compatibility         |

### 8. Advantages

#### 8.1 Faster Application Startup

The JVM can reuse class loading and linking information rather than repeating all preparation work.

This can reduce the time required to start an application.

#### 8.2 Improved Deployment Efficiency

Applications that start frequently can benefit from reduced JVM startup overhead.

This is relevant to containerized applications and microservice deployments.

#### 8.3 Reduced Repeated Processing

The JVM can avoid repeating certain class loading and linking operations across compatible executions.

#### 8.4 No Application Code Changes

AOT Cache is a JVM-level capability.

It does not require changes to:

* Java source code.
* Spring Boot business logic.
* Maven dependencies.
* Application APIs.

#### 8.5 Foundation for Future Optimizations

The AOT Cache provides a foundation for further JVM startup and warmup improvements.

Java 25 extends this direction with AOT Method Profiling through JEP 515, which is covered separately in this documentation series.

### 9. Limitations and Considerations

#### 9.1 Training Workload Quality

The effectiveness of the cache depends on the training execution.

If the training run does not represent the actual application startup behavior, some classes may not be included in the prepared information.

Use representative startup and application workflows.

#### 9.2 Cache Regeneration

A cache needs to be regenerated when important application or runtime characteristics change.

This introduces an additional build or deployment artifact to manage.

#### 9.3 Cache Compatibility

A cache generated for one JDK, application, operating system, or CPU architecture cannot be assumed to work in another environment.

Build pipelines must account for these requirements.

#### 9.4 Not a Replacement for Application Optimization

AOT Cache reduces JVM class loading and linking overhead.

It does not automatically optimize:

* Spring bean initialization.
* Database connections.
* External API calls.
* Database queries.
* Business logic.
* Network communication.

Application-level startup bottlenecks still need separate analysis.

#### 9.5 Additional Build and Deployment Complexity

The training and cache generation process introduces additional steps.

Teams need to manage cache generation, validation, versioning, and deployment alongside application artifacts.

### 10. Monitoring and Troubleshooting

#### 10.1 Verify AOT Cache Usage

Use CDS logging to inspect cache loading:

```
java \
  -XX:AOTCache=app.aot \
  -Xlog:cds \
  -jar application.jar
```

Review the logs to determine whether the JVM successfully loaded the cache.

#### 10.2 Monitor Class Loading

Enable class loading logs:

```
java \
  -XX:AOTCache=app.aot \
  -Xlog:class+load:file=class-loading.log \
  -jar application.jar
```

This helps identify where classes are loaded from and whether expected classes are being reused from the cache.

#### 10.3 Automatic Versus Strict Cache Loading

The JVM supports different AOT operating modes.

| Mode     | Purpose                                                                                         |
| -------- | ----------------------------------------------------------------------------------------------- |
| `auto`   | Automatically selects recording, cache usage, or no AOT mode depending on the supplied options. |
| `off`    | Disables AOT Cache usage.                                                                       |
| `record` | Executes the training phase.                                                                    |
| `create` | Creates the AOT Cache from a recorded configuration.                                            |
| `on`     | Requires the JVM to load the AOT Cache.                                                         |

For production, automatic mode is generally preferable because the application can continue running if the cache cannot be used.

Strict mode can be useful for debugging cache compatibility because the JVM fails instead of silently continuing without the cache.

#### 10.4 Metrics to Compare

When evaluating AOT Cache, compare:

| Metric                     | Purpose                                          |
| -------------------------- | ------------------------------------------------ |
| JVM startup time           | Measure JVM startup improvement.                 |
| Application readiness time | Measure time until the service accepts requests. |
| Class loading activity     | Understand repeated class loading.               |
| CPU utilization            | Identify startup CPU overhead.                   |
| Memory consumption         | Compare JVM memory usage.                        |
| Deployment time            | Evaluate overall rollout efficiency.             |
| Cache loading success      | Confirm that the cache is being used.            |

Use equivalent application versions, resource limits, and startup conditions for meaningful comparisons.

### 11. Compatibility and Migration

#### Java 21 to Java 25

| Area                           | Java 21                          | Java 25                          |
| ------------------------------ | -------------------------------- | -------------------------------- |
| CDS                            | Available                        | Available                        |
| AOT Cache                      | Not available                    | Available                        |
| AOT class loading and linking  | Not available through JEP 483    | Supported                        |
| Training and assembly workflow | Traditional CDS archive workflow | AOT recording and cache creation |
| Application code changes       | Not applicable                   | Not required                     |

#### Migration Recommendation

For applications upgrading from Java 21 to Java 25:

1. Identify services where JVM startup time is significant.
2. Evaluate AOT Cache for those services.
3. Add cache generation to the build or packaging workflow.
4. Generate the cache using the target Java 25 runtime.
5. Validate cache compatibility in the deployment environment.
6. Compare startup time and resource consumption against the existing deployment.

AOT Cache is an optimization, not a mandatory migration step.

### 12. Summary

AOT Class Loading and Linking, introduced in Java 24, allows the JVM to reuse prepared class loading and linking information across application executions.

It introduces a three-phase workflow:

1. **Training:** Execute the application and record class information.
2. **Assembly:** Generate the AOT Cache.
3. **Production:** Reuse the cache during subsequent application startup.

For Spring Boot microservices and containerized backend applications, this can reduce repeated JVM startup work, especially when services are frequently restarted or scaled.

Java 25 retains this capability and builds on the AOT foundation with additional improvements, including AOT Method Profiling through JEP 515.

The key takeaway is that **AOT Cache moves some JVM preparation work from application startup to an earlier training and assembly process, allowing compatible production executions to start more efficiently.**

### 13. References

* [JEP 483 – Ahead-of-Time Class Loading & Linking](https://openjdk.org/jeps/483)
* [Java 25 – `java` Command and AOT Cache Options](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)
* [Java 24 – `java` Command and AOT Cache Options](https://docs.oracle.com/en/java/javase/24/docs/specs/man/java.html)
* [Spring Framework – JVM AOT Cache](https://docs.spring.io/spring-framework/reference/integration/aot-cache.html)
* [Spring Boot – Class Data Sharing and AOT Cache](https://docs.spring.io/spring-boot/3.5/reference/packaging/class-data-sharing.html)
* [JEP 515 – Ahead-of-Time Method Profiling](https://openjdk.org/jeps/515)
