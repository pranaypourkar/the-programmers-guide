# Compact Object Headers

<table data-header-hidden><thead><tr><th width="268.5"></th><th></th></tr></thead><tbody><tr><td>Property</td><td>Details</td></tr><tr><td>JEP</td><td><a href="https://openjdk.org/jeps/519">JEP 519 – Compact Object Headers</a></td></tr><tr><td>Introduced experimentally</td><td>Java 24 – JEP 450</td></tr><tr><td>Finalized</td><td>Java 25</td></tr><tr><td>Status</td><td>Final</td></tr><tr><td>Category</td><td>JVM and Performance</td></tr><tr><td>Related technology</td><td>HotSpot JVM, Object Layout, Class Data Sharing</td></tr></tbody></table>

### 1. Overview

Java 25 introduces **Compact Object Headers** as a product feature, allowing the JVM to reduce the memory overhead associated with Java objects.

Every Java object stored in the heap has an object header containing JVM metadata. This metadata is used for operations such as:

* Identifying the object's class.
* Managing synchronization and locking.
* Maintaining object identity hash information.
* Supporting garbage collection.

Traditionally, object headers on 64-bit HotSpot JVMs occupy either 96 or 128 bits, depending on the object layout and pointer configuration.

Compact Object Headers reduce this to **64 bits (8 bytes)**.

This can reduce the memory footprint of applications that create or retain large numbers of objects.

The main benefits include:

* Reduced heap memory consumption.
* Improved memory density.
* Better CPU cache locality in object-heavy workloads.
* Potential improvements in application performance.
* Reduced memory pressure for applications with large object graphs.

The feature was introduced experimentally in Java 24 and promoted to a product feature in Java 25.

**Important:** Compact Object Headers are not enabled by default in Java 25. They must be explicitly enabled using a JVM option.

### 2. Problem Statement

#### 2.1 Understanding Java Object Memory Layout

When Java creates an object, the JVM allocates memory in the heap.

The allocated memory generally contains:

1. Object header.
2. Instance fields.
3. Padding for object alignment, when required.

Consider:

```
public class Customer {

    private long customerId;
    private int age;
    private boolean active;
}
```

The actual memory footprint of a `Customer` object includes more than its declared fields.

The JVM also needs space for object metadata and alignment.

For applications containing millions of objects, this overhead can become significant.

#### 2.2 Traditional Object Header

A traditional 64-bit HotSpot object header generally consists of:

<table data-header-hidden><thead><tr><th width="155.5"></th><th></th><th></th></tr></thead><tbody><tr><td>Component</td><td>Typical size</td><td>Purpose</td></tr><tr><td>Mark Word</td><td>8 bytes</td><td>Stores object metadata such as locking state, identity hash information and GC-related information.</td></tr><tr><td>Class Pointer</td><td>4 or 8 bytes</td><td>Identifies the object's class metadata.</td></tr><tr><td>Total</td><td>12 or 16 bytes</td><td>Traditional header size before object alignment.</td></tr></tbody></table>

With compressed class pointers enabled, the class pointer typically occupies 4 bytes.

Without compressed class pointers, it can occupy 8 bytes.

The resulting object size is also influenced by object alignment, which is typically 8 bytes.

#### 2.3 Impact on Object-Heavy Applications

Consider a backend application maintaining:

* Millions of customer records.
* Large transaction histories.
* In-memory caches.
* Collections of payment objects.
* Complex domain object graphs.
* Deserialized API response models.

Even small amounts of overhead per object can accumulate into substantial heap consumption.

For example, if an application maintains several million objects, reducing the header size can save a meaningful amount of memory without changing the application's data model.

**The challenge:** Reduce per-object memory overhead while preserving the JVM's ability to manage object identity, synchronization, and garbage collection.

### 3. What Changed in Java 25?

Java 25 promotes Compact Object Headers from an experimental feature to a product feature.

The feature was initially introduced in Java 24 through JEP 450.

#### Java 24 – Experimental

Compact Object Headers could be enabled using:

```
java \
  -XX:+UnlockExperimentalVMOptions \
  -XX:+UseCompactObjectHeaders \
  -jar application.jar
```

The experimental VM options flag was required.

#### Java 25 – Product Feature

Java 25 removes the need for the experimental options unlock:

```
java \
  -XX:+UseCompactObjectHeaders \
  -jar application.jar
```

However, the feature remains disabled by default.

#### Version Comparison

| Area                     | Java 21        | Java 24                      | Java 25               |
| ------------------------ | -------------- | ---------------------------- | --------------------- |
| Compact Object Headers   | Not available  | Experimental                 | Final product feature |
| Header size with feature | Not applicable | 8 bytes                      | 8 bytes               |
| Enablement               | Not available  | Requires experimental unlock | Direct JVM option     |
| Enabled by default       | No             | No                           | No                    |
| Application code changes | Not applicable | Not required                 | Not required          |

The important Java 25 change is the promotion to a supported product feature, not a change to the underlying 64-bit compact header design.

### 4. How It Works

#### 4.1 Traditional Object Header

A traditional object header contains two main components:

```
+-----------------------------+
|          Mark Word          |
|           64 bits           |
+-----------------------------+
|         Class Pointer       |
|          32 bits            |
+-----------------------------+
```

With compressed class pointers, this represents a 96-bit header.

Without compressed class pointers, the header can be 128 bits.

#### 4.2 Compact Object Header

Compact Object Headers combine the required information into a single 64-bit word.

```
+-------------------------------------------+
|           Compact Object Header           |
|                  64 bits                  |
+-------------------------------------------+
```

The JVM uses a more compact encoding to represent class information and other object metadata.

This allows the header to occupy 8 bytes instead of the traditional 12 or 16 bytes.

#### 4.3 What Is Stored in the Header?

The header contains information needed by the JVM, including:

* Object class identification.
* Object locking state.
* Identity hash information.
* Garbage collection-related state.

The compact representation changes how the JVM encodes and manages this information.

It does not remove the metadata requirements.

#### 4.4 Memory Savings

The theoretical header reduction is:

| Traditional header | Compact header | Reduction |
| ------------------ | -------------- | --------- |
| 12 bytes           | 8 bytes        | 4 bytes   |
| 16 bytes           | 8 bytes        | 8 bytes   |

However, actual allocated-object savings depend on object alignment and the size of the object's fields.

The Java 25 documentation describes an average heap footprint reduction of approximately **4 bytes per object**.

This is an average, not a guarantee that every object becomes exactly 4 bytes smaller.

### 5. Practical Backend Use Cases

#### 5.1 Banking and Financial Applications

Consider a banking application maintaining large numbers of domain objects:

* Customer.
* Account.
* Transaction.
* Beneficiary.
* Payment.
* Card.
* Account balance.

An application processing and caching millions of these objects can spend a considerable amount of heap memory on object metadata.

Compact Object Headers reduce this overhead.

#### 5.2 In-Memory Caching

Consider a backend service using Redis for distributed caching and Caffeine for local in-memory caching.

The local cache may contain thousands or millions of Java objects.

For example:

```
public record AccountDetails(
        String accountNumber,
        String accountType,
        BigDecimal balance,
        String currency
) {
}
```

Each cached value is a Java object with its own object header.

Reducing the per-object overhead can improve the memory efficiency of object-heavy local caches.

The actual savings depend on the number of retained objects and their overall memory layout.

#### 5.3 Transaction Processing

Transaction-processing systems frequently create and retain objects representing:

* Transaction requests.
* Transaction responses.
* Payment details.
* Validation results.
* Audit records.
* Intermediate processing states.

When these workloads involve millions of objects, reducing object-header overhead can contribute to lower heap consumption.

#### 5.4 Event-Driven Applications

Applications consuming messages from Kafka, JMS, or other messaging systems often deserialize messages into Java objects.

For example:

```
public record PaymentEvent(
        String paymentId,
        String customerId,
        BigDecimal amount,
        String status
) {
}
```

If the application processes and retains a large number of event objects, Compact Object Headers can reduce the memory overhead associated with those objects.

#### 5.5 Containerized Microservices

In Kubernetes deployments, reducing heap consumption can help improve memory efficiency.

Potential benefits include:

* More efficient use of container memory limits.
* Reduced heap pressure.
* Better memory density.
* Potentially higher service density on a node.

However, the total container memory footprint also includes metaspace, thread stacks, direct buffers, code cache, and other native allocations.

Reducing object headers does not automatically reduce total container memory by the same percentage.

### 6. Advantages

#### 6.1 Reduced Heap Consumption

The most direct benefit is reducing the memory required to represent Java objects.

This is particularly useful for applications with large numbers of small objects.

#### 6.2 Improved Memory Density

More objects can fit into the same heap capacity.

This can improve the memory efficiency of applications with large object graphs.

#### 6.3 Better CPU Cache Locality

Smaller objects can improve memory locality in object-heavy workloads.

More useful object data may fit within CPU cache lines, potentially reducing memory access overhead.

#### 6.4 Potential Garbage Collection Improvements

A smaller live heap footprint can reduce memory pressure and may reduce the amount of data the garbage collector needs to process.

The actual impact depends on the collector and workload.

#### 6.5 No Application Code Changes

Compact Object Headers are implemented inside the JVM.

No changes are required to:

* Java classes.
* Entity models.
* DTOs.
* Spring Boot configuration.
* Maven dependencies.

### 7. Limitations and Considerations

#### 7.1 Not Enabled by Default

Java 25 does not enable Compact Object Headers automatically.

The feature must be explicitly enabled:

```
-XX:+UseCompactObjectHeaders
```

#### 7.2 Class Count Limitation

Compact Object Headers impose a limit of approximately **4 million distinct loaded classes**.

Applications expected to load this many different classes cannot use this feature.

This is unlikely to affect typical backend applications, but large application servers, plugin-heavy platforms, or systems with extensive dynamic class loading should evaluate this constraint.

#### 7.3 Actual Savings Depend on Object Layout

Not every object benefits equally.

For small objects, header reduction can represent a significant percentage of the total object size.

For large objects, such as objects containing large arrays, the header reduction may be relatively insignificant.

Object alignment can also affect the final allocated size.

#### 7.4 Performance Must Be Measured

Although compact headers can improve performance, the impact varies by workload.

Applications should be benchmarked with and without the option before enabling it broadly in production.

#### 7.5 JVM Implementation Dependency

Compact Object Headers are a HotSpot JVM feature.

Do not assume that every Java implementation supports the same JVM option or object layout.

Verify support with the specific JDK distribution used in production.

#### 7.6 Not the Same as Compressed OOPs

Compact Object Headers and Compressed Ordinary Object Pointers (Compressed OOPs) address different memory overheads.

| Feature                | Purpose                                |
| ---------------------- | -------------------------------------- |
| Compressed OOPs        | Reduces the size of object references. |
| Compact Object Headers | Reduces the size of object headers.    |

These features should not be treated as interchangeable.

Compact Object Headers use compressed class information in their encoding. They do not simply replace Compressed OOPs.

### 8. Configuration and Monitoring

#### 8.1 Enable Compact Object Headers

For Java 25:

```
java \
  -XX:+UseCompactObjectHeaders \
  -jar application.jar
```

No experimental unlock option is required.

#### 8.2 Verify the JVM Option

Use:

```
java \
  -XX:+PrintFlagsFinal \
  -version | grep UseCompactObjectHeaders
```

The output should show:

```
bool UseCompactObjectHeaders = true
```

The option can also be inspected using JVM diagnostic tools such as `jcmd`.

#### 8.3 Run with Garbage Collection Logging

To compare memory behavior:

```
java \
  -XX:+UseCompactObjectHeaders \
  -Xlog:gc*,safepoint:file=gc-compact.log:time,uptime,level,tags \
  -jar application.jar
```

Run a baseline without the option and compare the results under equivalent workload conditions.

#### 8.4 Measure Object Layout

Tools such as Java Object Layout (JOL) can help inspect actual object layouts.

For example, the following code prints the memory layout of a class:

```
import org.openjdk.jol.info.ClassLayout;

public class ObjectLayoutExample {

    static class Customer {
        private long customerId;
        private int age;
        private boolean active;
    }

    public static void main(String[] args) {
        System.out.println(
                ClassLayout.parseClass(Customer.class)
                        .toPrintable()
        );
    }
}
```

Maven dependency:

```
<dependency>
    <groupId>org.openjdk.jol</groupId>
    <artifactId>jol-core</artifactId>
    <version>0.17</version>
</dependency>
```

Run the same application with and without Compact Object Headers enabled to compare the reported object layouts.

JOL reports the layout of objects under the JVM configuration being used; it does not itself enable compact headers.

#### 8.5 Metrics to Monitor

| Metric                 | Purpose                                         |
| ---------------------- | ----------------------------------------------- |
| Heap used              | Measure actual heap consumption.                |
| Live-set size          | Understand retained object memory.              |
| Allocation rate        | Understand object creation activity.            |
| GC frequency           | Identify changes in collection frequency.       |
| GC pause duration      | Evaluate garbage collection impact.             |
| Container memory usage | Observe total process memory consumption.       |
| Application throughput | Detect performance improvements or regressions. |
| Request latency        | Compare application response times.             |

### 9. Compatibility and Migration

#### Java 21 to Java 25

Compact Object Headers are not available as a standard feature in Java 21.

Java 24 introduced them experimentally, and Java 25 promotes them to a product feature.

| Area                     | Java 21             | Java 24                        | Java 25                        |
| ------------------------ | ------------------- | ------------------------------ | ------------------------------ |
| Compact Object Headers   | Not available       | Experimental                   | Product feature                |
| JVM option               | Not available       | `-XX:+UseCompactObjectHeaders` | `-XX:+UseCompactObjectHeaders` |
| Experimental unlock      | Not applicable      | Required                       | Not required                   |
| Default behavior         | Traditional headers | Traditional headers            | Traditional headers            |
| Application code changes | Not applicable      | Not required                   | Not required                   |

#### Migration Recommendation

For applications upgrading to Java 25:

1. Identify services with high heap consumption.
2. Analyze object allocation and retention patterns.
3. Evaluate whether the application maintains large numbers of small objects.
4. Enable Compact Object Headers in a non-production environment.
5. Compare heap usage, GC behavior, throughput, and latency.
6. Validate compatibility with the production JDK distribution.
7. Roll out gradually if the benchmark results are positive.

Do not enable the feature across every service without measuring its impact.

### 10. Summary

Compact Object Headers reduce the object header size in HotSpot from 96 or 128 bits to 64 bits.

The feature was introduced experimentally in Java 24 and finalized in Java 25 through JEP 519.

For object-heavy backend applications, this can reduce heap consumption and improve memory efficiency without changing application code.

It is particularly relevant to systems that maintain large numbers of small objects, such as banking services, transaction-processing systems, local caches, and event-driven applications.

To enable the feature in Java 25:

```
-XX:+UseCompactObjectHeaders
```

Remember that it remains disabled by default and has a limit of approximately 4 million distinct loaded classes.

The key takeaway is that **Compact Object Headers reduce JVM object metadata overhead, allowing applications to represent large numbers of Java objects more efficiently.**

### 11. References

* [JEP 519 – Compact Object Headers](https://openjdk.org/jeps/519)
* [JEP 450 – Compact Object Headers (Experimental)](https://openjdk.org/jeps/450)
* [Java 25 – `java` Command and JVM Options](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)
* [Java 25 – Garbage Collection Tuning: Other Considerations](https://docs.oracle.com/en/java/javase/25/gctuning/other-considerations.html)
* [Java Object Layout (JOL)](https://openjdk.org/projects/code-tools/jol/)
* [JDK 25 Release Notes](https://www.oracle.com/java/technologies/javase/25all-relnotes.html)
