# Stream Gatherers

**JEP:** 485\
**Status:** Final\
**Introduced:** Java 22 (Preview)\
**Finalized:** Java 24\
**Available in:** Java 24 and later, including Java 25\
**Package:** `java.util.stream`

**Evolution history:**

| Java Version | JEP     | Status                      |
| ------------ | ------- | --------------------------- |
| Java 22      | JEP 461 | First Preview               |
| Java 23      | JEP 473 | Second Preview              |
| Java 24      | JEP 485 | Final                       |
| Java 25      | —       | Available as a standard API |

***

### 1. Overview

The Stream API, introduced in Java 8, provides a declarative way to process collections and sequences of data.

It offers several built-in intermediate operations:

* `filter()`
* `map()`
* `flatMap()`
* `distinct()`
* `sorted()`
* `limit()`
* `skip()`
* `takeWhile()`
* `dropWhile()`

However, developers often need transformations that are not directly supported by these operations.

Examples include:

* Grouping stream elements into fixed-size batches.
* Creating sliding windows over a sequence.
* Calculating running totals.
* Removing consecutive duplicate elements.
* Performing incremental aggregation.
* Transforming elements concurrently while preserving encounter order.

Previously, implementing these operations often required collecting the stream into a collection, writing custom loops, or creating additional utility methods.

**Stream Gatherers** introduce a way to define custom intermediate operations that can be integrated directly into a Stream pipeline.

The API provides:

* `Gatherer` — the interface for defining custom intermediate operations.
* `Gatherers` — a utility class containing commonly used built-in gatherers.
* `Stream.gather()` — the method used to apply a gatherer to a stream.

### 2. Problem Statement

Consider a requirement to group transaction records into batches of three.

A traditional Stream API approach might first collect the records and then manually split the collection:

```
import java.util.ArrayList;
import java.util.List;

public class TransactionBatchExample {

    public static void main(String[] args) {

        List<Integer> transactions =
            List.of(100, 200, 300, 400, 500, 600, 700);

        List<List<Integer>> batches = new ArrayList<>();

        for (int i = 0; i < transactions.size(); i += 3) {
            batches.add(
                transactions.subList(
                    i,
                    Math.min(i + 3, transactions.size())
                )
            );
        }

        batches.forEach(System.out::println);
    }
}
```

This works, but the transformation is outside the Stream pipeline.

Other requirements, such as sliding windows or stateful transformations, can require even more custom logic.

Gatherers address this limitation by allowing developers to implement reusable intermediate operations.

The result can be composed with existing Stream operations:

```
transactions.stream()
    .filter(...)
    .gather(...)
    .map(...)
    .toList();
```

### 3. What's New in Java 25

#### 3.1 The gather() Intermediate Operation

Java 24 introduced the following method to the `Stream` interface:

```
<R> Stream<R> gather(Gatherer<? super T, ?, R> gatherer);
```

The method applies a gatherer to the input stream and returns a new stream containing the gatherer's output.

Example:

```
import java.util.List;
import java.util.stream.Gatherers;

public class FixedWindowExample {

    public static void main(String[] args) {

        List<Integer> numbers =
            List.of(1, 2, 3, 4, 5, 6, 7, 8);

        List<List<Integer>> windows = numbers.stream()
            .gather(Gatherers.windowFixed(3))
            .toList();

        windows.forEach(System.out::println);
    }
}
```

Output:

```
[1, 2, 3]
[4, 5, 6]
[7, 8]
```

Unlike a terminal operation, `gather()` produces another stream. This means additional intermediate and terminal operations can follow it.

#### 3.2 Built-in Gatherers

Java provides five built-in gatherers through the `Gatherers` utility class.

| Gatherer                                | Purpose                                               | Transformation |
| --------------------------------------- | ----------------------------------------------------- | -------------- |
| `windowFixed(size)`                     | Groups elements into fixed-size windows               | Many-to-many   |
| `windowSliding(size)`                   | Creates overlapping windows                           | Many-to-many   |
| `fold(initial, folder)`                 | Performs an ordered aggregation                       | Many-to-one    |
| `scan(initial, scanner)`                | Produces incremental accumulated values               | One-to-one     |
| `mapConcurrent(maxConcurrency, mapper)` | Processes elements concurrently using virtual threads | One-to-one     |

These cover several common stream-processing requirements without requiring developers to implement a custom gatherer.

#### 3.3 Fixed Windows — windowFixed()

`windowFixed()` groups elements into consecutive windows of a specified size.

Example:

```
import java.util.List;
import java.util.stream.Gatherers;

public class FixedWindowExample {

    public static void main(String[] args) {

        List<Integer> numbers =
            List.of(1, 2, 3, 4, 5, 6, 7, 8);

        List<List<Integer>> windows = numbers.stream()
            .gather(Gatherers.windowFixed(3))
            .toList();

        windows.forEach(System.out::println);
    }
}
```

Output:

```
[1, 2, 3]
[4, 5, 6]
[7, 8]
```

Important characteristics:

* Elements are grouped according to their encounter order.
* The final window can contain fewer elements than the requested window size.
* An empty input stream produces no windows.
* A window size less than one throws `IllegalArgumentException`.
* The produced window lists are unmodifiable.

This is useful for processing records in batches.

#### 3.4 Sliding Windows — windowSliding()

`windowSliding()` creates overlapping windows.

Each subsequent window contains the elements from the previous window, excluding the oldest element and including the next input element.

Example:

```
import java.util.List;
import java.util.stream.Gatherers;

public class SlidingWindowExample {

    public static void main(String[] args) {

        List<Integer> numbers =
            List.of(1, 2, 3, 4, 5, 6, 7, 8);

        List<List<Integer>> windows = numbers.stream()
            .gather(Gatherers.windowSliding(3))
            .toList();

        windows.forEach(System.out::println);
    }
}
```

Output:

```
[1, 2, 3]
[2, 3, 4]
[3, 4, 5]
[4, 5, 6]
[5, 6, 7]
[6, 7, 8]
```

Important characteristics:

* Each window contains consecutive elements.
* Adjacent windows overlap.
* If the input contains fewer elements than the window size, one window containing all input elements is produced.
* An empty input stream produces no windows.
* The produced window lists are unmodifiable.

This is useful for rolling calculations, moving averages, and sequence-based analysis.

#### 3.5 Folding — fold()

`fold()` performs an ordered aggregation over the input stream and produces a single aggregated result.

Example:

```
import java.util.Optional;
import java.util.stream.Gatherers;
import java.util.stream.Stream;

public class FoldExample {

    public static void main(String[] args) {

        Optional<Integer> total = Stream.of(100, 200, 300, 400)
            .gather(
                Gatherers.fold(
                    () -> 0,
                    Integer::sum
                )
            )
            .findFirst();

        System.out.println(total.orElse(0));
    }
}
```

Output:

```
1000
```

The initial supplier provides the initial aggregation value. The folder function combines the current aggregate with each incoming element.

Unlike a parallel reduction, `fold()` is specifically intended for ordered reductions where a combiner function cannot be provided or where the operation is inherently order-dependent.

Use `Stream.reduce()` for ordinary reductions when it expresses the requirement clearly and supports the desired parallel behaviour.

#### 3.6 Incremental Accumulation — scan()

`scan()` performs an incremental accumulation and emits every intermediate result.

Example:

```
import java.util.List;
import java.util.stream.Gatherers;

public class ScanExample {

    public static void main(String[] args) {

        List<Integer> amounts =
            List.of(100, 200, 300, 400);

        List<Integer> runningTotals = amounts.stream()
            .gather(
                Gatherers.scan(
                    () -> 0,
                    Integer::sum
                )
            )
            .toList();

        System.out.println(runningTotals);
    }
}
```

Output:

```
[100, 300, 600, 1000]
```

The scanner receives:

1. The current accumulated value.
2. The next input element.

It calculates a new accumulated value, which is emitted downstream.

This differs from `reduce()`, which produces a single final result.

Typical use cases include:

* Running totals.
* Cumulative transaction amounts.
* Incremental calculations.
* Prefix aggregation.

#### 3.7 Concurrent Mapping — mapConcurrent()

`mapConcurrent()` executes a mapping function concurrently with a configured maximum concurrency.

It uses virtual threads and preserves the encounter order of the stream.

Example:

```
import java.util.List;
import java.util.stream.Gatherers;

public class ConcurrentMappingExample {

    public static void main(String[] args) {

        List<String> services = List.of(
            "account-service",
            "payment-service",
            "notification-service"
        );

        List<String> results = services.stream()
            .gather(
                Gatherers.mapConcurrent(
                    3,
                    service -> checkService(service)
                )
            )
            .toList();

        results.forEach(System.out::println);
    }

    private static String checkService(String service) {

        // Represents an operation that may block,
        // such as calling an external service.

        return service + " checked";
    }
}
```

The configured concurrency limit is three.

Important characteristics:

* Mapping functions can execute concurrently.
* Virtual threads are used for the concurrent tasks.
* The maximum number of concurrent operations is configurable.
* Encounter order is preserved in the resulting stream.
* Exceptions from mapping operations are propagated as runtime exceptions.
* Cancellation of in-progress tasks is best-effort when downstream no longer needs additional elements.

This is particularly relevant when a stream needs to perform independent blocking operations.

However, `mapConcurrent()` is not a general replacement for a properly designed asynchronous or reactive processing architecture.

### 4. How It Works

#### 4.1 Gatherer Architecture

A gatherer transforms input elements into output elements.

Unlike a typical stateless intermediate operation, it can maintain internal state and use that state to influence how subsequent elements are processed.

The general structure is:

```
Input Stream
     |
     v
Gatherer
     |
     +---- Initializer
     |
     +---- Integrator
     |
     +---- Combiner (optional)
     |
     +---- Finisher (optional)
     |
     v
Output Stream
     |
     v
Next Stream Operation
```

The `Gatherer<T, A, R>` interface uses three type parameters:

| Parameter | Meaning             |
| --------- | ------------------- |
| `T`       | Input element type  |
| `A`       | Internal state type |
| `R`       | Output element type |

For example:

```
Gatherer<Integer, List<Integer>, List<Integer>>
```

This represents a gatherer that consumes integers, maintains a list as internal state, and emits lists of integers.

#### 4.2 Initializer

The initializer creates the gatherer's private state.

```
Supplier<A> initializer();
```

It is useful when a gatherer needs to remember information across multiple input elements.

For example, a gatherer that removes consecutive duplicates needs to remember the previously encountered element.

The initializer is optional when the gatherer does not need state.

#### 4.3 Integrator

The integrator is the core processing function.

```
Gatherer.Integrator<A, T, R> integrator();
```

It receives:

* The current state.
* The next input element.
* A downstream object to which output elements can be pushed.

An integrator can:

* Update internal state.
* Emit zero, one, or multiple output elements.
* Stop processing additional input elements.

Its return value indicates whether more input elements should be integrated:

* `true` — continue processing.
* `false` — short-circuit the gatherer.

#### 4.4 Combiner

The combiner combines two intermediate states.

```
BinaryOperator<A> combiner();
```

It is relevant when a gatherer is evaluated in parallel.

For parallel processing, the input can be partitioned and processed independently. The combiner then merges the resulting states.

If a gatherer uses the default combiner, it cannot be evaluated in parallel, even if the upstream stream is marked as parallel.

Do not implement a combiner unless the operation can be correctly divided and recombined while preserving its required semantics.

#### 4.5 Finisher

The finisher executes after the input has been processed.

```
BiConsumer<A, Gatherer.Downstream<? super R>> finisher();
```

It can inspect the final state and emit additional output elements.

This is useful when a gatherer buffers input elements and needs to emit remaining data at the end of the stream.

For example, a custom batching gatherer may need to emit a partially filled final batch.

The finisher is optional.

#### 4.6 Comparing Gatherer and Collector

Gatherers and collectors both support custom stream-processing behaviour, but they serve different purposes.

| Aspect           | Gatherer                                                | Collector                                      |
| ---------------- | ------------------------------------------------------- | ---------------------------------------------- |
| Stream position  | Intermediate operation                                  | Terminal operation                             |
| Stream output    | Produces another stream                                 | Produces a final result                        |
| State management | Supported                                               | Supported                                      |
| Transformation   | Input elements can produce zero or more output elements | Elements contribute to a final result          |
| Composition      | Can be composed with other gatherers                    | Can be used as a terminal collection operation |
| Short-circuiting | Integrator can stop processing input                    | Not its primary purpose                        |
| Typical use      | Custom stream transformations                           | Collecting or reducing stream elements         |

Example of a collector:

```
List<String> names = employees.stream()
    .map(Employee::name)
    .toList();
```

Example of a gatherer:

```
List<List<Integer>> batches = transactions.stream()
    .gather(Gatherers.windowFixed(100))
    .toList();
```

The first example collects transformed elements into a final list. The second creates a stream of batches, which can still be processed by additional stream operations.

#### 4.7 Composing Gatherers

Gatherers can be composed using `andThen()`.

Example:

```
import java.util.stream.Gatherer;
import java.util.stream.Gatherers;
import java.util.stream.Stream;

public class GathererCompositionExample {

    public static void main(String[] args) {

        Gatherer<Integer, ?, Integer> runningTotal =
            Gatherers.scan(
                () -> 0,
                Integer::sum
            );

        Gatherer<Integer, ?, String> toText =
            Gatherers.fold(
                () -> "",
                (result, value) ->
                    result.isEmpty()
                        ? String.valueOf(value)
                        : result + ";" + value
            );

        String result = Stream.of(1, 2, 3, 4, 5)
            .gather(runningTotal.andThen(toText))
            .findFirst()
            .orElse("");

        System.out.println(result);
    }
}
```

Output:

```
1;3;6;10;15
```

The same transformation can be expressed by applying the gatherers successively:

```
String result = Stream.of(1, 2, 3, 4, 5)
    .gather(runningTotal)
    .gather(toText)
    .findFirst()
    .orElse("");
```

Composition allows custom transformations to be built from smaller reusable operations.

### 5. Creating a Custom Gatherer

Built-in gatherers cover common scenarios, but developers can implement their own intermediate operations.

Consider a requirement to remove only consecutive duplicate elements.

For example:

```
Input:
A, A, B, B, B, C, A, A

Output:
A, B, C, A
```

The standard `distinct()` operation removes all duplicates while preserving the first occurrence. That is different from removing only consecutive duplicates.

A custom gatherer can implement this behaviour.

#### 5.1 Implementation

```
import java.util.Objects;
import java.util.stream.Gatherer;

public final class ConsecutiveDistinctGatherer {

    private ConsecutiveDistinctGatherer() {
    }

    public static <T> Gatherer<T, ?, T> distinctConsecutive() {

        class State {
            private boolean seen;
            private T previous;
        }

        return Gatherer.ofSequential(
            State::new,
            Gatherer.Integrator.of(
                (state, element, downstream) -> {

                    if (state.seen
                            && Objects.equals(state.previous, element)) {
                        return true;
                    }

                    state.seen = true;
                    state.previous = element;

                    return downstream.push(element);
                }
            )
        );
    }
}
```

#### 5.2 Usage

```
import java.util.List;
import java.util.stream.Stream;

public class ConsecutiveDistinctExample {

    public static void main(String[] args) {

        List<String> values = Stream.of(
                "A", "A", "B", "B", "B", "C", "A", "A"
            )
            .gather(
                ConsecutiveDistinctGatherer.distinctConsecutive()
            )
            .toList();

        System.out.println(values);
    }
}
```

Output:

```
[A, B, C, A]
```

#### 5.3 Implementation Explanation

| Component           | Responsibility                                                          |
| ------------------- | ----------------------------------------------------------------------- |
| `State`             | Stores whether an element has been encountered and the previous element |
| `initializer`       | Creates a new state instance                                            |
| `integrator`        | Compares the current element with the previous element                  |
| `downstream.push()` | Emits the element when it is not a consecutive duplicate                |
| `ofSequential()`    | Declares that the gatherer is sequential                                |

This implementation deliberately uses `ofSequential()` because the state depends on encounter order and no parallel combiner has been implemented.

A custom gatherer should not be marked as parallelizable unless its state-combination behaviour is correct.

### 6. Practical Use Cases

#### 6.1 Batch Processing of Transactions

A backend service may need to process transactions in fixed-size batches.

```
List<List<Transaction>> batches = transactions.stream()
    .gather(Gatherers.windowFixed(100))
    .toList();
```

Each batch can then be passed to a downstream processing stage.

This can help organize batch-oriented processing, although it does not itself provide database transaction management or external API batching.

#### 6.2 Rolling Transaction Analysis

A sliding window can be useful when analyzing recent transaction sequences.

```
List<List<Transaction>> recentWindows = transactions.stream()
    .gather(Gatherers.windowSliding(5))
    .toList();
```

Each window contains five consecutive transactions, except when the entire input contains fewer than five elements.

Possible applications include:

* Rolling transaction analysis.
* Recent activity calculations.
* Sequence-based fraud indicators.
* Moving averages.

For financial or fraud-detection use cases, the business rules and precision requirements must be implemented separately.

#### 6.3 Cumulative Account Balances

A running balance can be calculated using `scan()`.

```
List<BigDecimal> balances = transactions.stream()
    .map(Transaction::amount)
    .gather(
        Gatherers.scan(
            () -> BigDecimal.ZERO,
            BigDecimal::add
        )
    )
    .toList();
```

This produces the balance after each transaction, assuming the transaction amounts are already correctly signed and ordered.

Unlike `double`, `BigDecimal` is suitable for decimal financial calculations where precision matters.

#### 6.4 Concurrent External Calls

A backend application may need to enrich multiple independent records using external calls.

```
List<CustomerProfile> profiles = customers.stream()
    .gather(
        Gatherers.mapConcurrent(
            10,
            customer -> customerClient.fetchProfile(customer.id())
        )
    )
    .toList();
```

This demonstrates bounded concurrent mapping.

The configured limit is ten concurrent mapping tasks. The operation preserves the encounter order of the input in its output.

This approach is most appropriate for independent blocking operations. Consider service-level rate limits, connection-pool capacity, timeout policies, cancellation behaviour, and downstream backpressure before using it in production.

#### 6.5 Event Stream Transformation

A custom gatherer can maintain state while processing an event sequence.

Possible use cases include:

* Removing consecutive duplicate events.
* Grouping events into windows.
* Detecting simple sequences.
* Producing incremental summaries.
* Filtering based on previously observed elements.

For more complex event-processing requirements, dedicated stream-processing platforms may be more appropriate.

### 7. Advantages

* **Extensible Stream API:** Developers can create custom intermediate operations instead of implementing every transformation manually.
* **Reusable transformations:** A gatherer can be extracted into a utility and reused across multiple pipelines.
* **Stateful processing:** Gatherers can maintain internal state across input elements.
* **Flexible output cardinality:** One input can produce zero, one, or multiple output elements.
* **Short-circuiting:** Custom gatherers can stop processing when additional input is no longer needed.
* **Composition:** Multiple gatherers can be combined using `andThen()` or successive `gather()` operations.
* **Built-in concurrency:** `mapConcurrent()` supports bounded concurrent mapping using virtual threads.
* **Integration with existing streams:** Gatherers work alongside familiar operations such as `filter()`, `map()`, and `toList()`.

### 8. Limitations and Considerations

#### 8.1 Not Every Stream Transformation Needs a Gatherer

Prefer existing Stream operations when they already express the requirement.

For example:

```
stream.filter(...).map(...).toList();
```

is clearer than implementing a custom gatherer that performs the same operation.

Use gatherers when the transformation genuinely requires state, custom output behaviour, windowing, short-circuiting, or another capability that built-in operations do not express cleanly.

#### 8.2 Parallel Processing Requires a Correct Combiner

A gatherer is not automatically parallelizable.

To support parallel evaluation, its combiner must correctly merge independently accumulated states.

An incorrect combiner can produce incorrect results.

For order-dependent operations, a sequential gatherer may be the appropriate choice.

#### 8.3 Stateful Gatherers Need Careful Design

Stateful gatherers must manage their internal state correctly.

Consider:

* State initialization.
* State updates.
* Output ordering.
* Finalization.
* Behaviour with empty input.
* Behaviour when downstream short-circuits.
* Parallel state combination, if supported.

Avoid sharing mutable state between separate gatherer evaluations.

#### 8.4 Memory Usage

Windowing operations buffer elements.

For example, `windowFixed(1000)` can require substantial memory when processing large input streams.

The API documentation also notes that window lists may be allocated contiguously and eagerly for efficiency.

Avoid unnecessarily large window sizes, especially when processing large datasets.

#### 8.5 mapConcurrent() Is Not a Universal Concurrency Solution

`mapConcurrent()` is useful for bounded concurrent mapping, particularly when operations block.

However:

* It does not automatically make CPU-intensive work faster.
* It does not replace a reactive architecture.
* It does not remove the need for timeouts and error handling.
* It does not guarantee immediate cancellation of in-progress operations.
* The configured concurrency should respect external service and resource limits.

#### 8.6 Performance Must Be Measured

Gatherers provide a more expressive API, but they are not inherently faster than loops, collectors, or existing Stream operations.

Benchmark the actual workload, especially when:

* Processing large collections.
* Allocating many intermediate windows.
* Using custom stateful gatherers.
* Performing concurrent operations.
* Running pipelines in parallel.

### 9. Compatibility and Migration

#### 9.1 Java Version Compatibility

| Java Version | Availability                         |
| ------------ | ------------------------------------ |
| Java 21      | Not available                        |
| Java 22      | Preview — JEP 461                    |
| Java 23      | Second Preview — JEP 473             |
| Java 24      | Final — JEP 485                      |
| Java 25      | Final API, no preview flags required |

Stream Gatherers are part of the standard Java API from Java 24.

Applications running on Java 21 cannot use this API without changing their runtime baseline or adopting an alternative implementation.

#### 9.2 Maven Configuration

For Java 25 projects:

```
<properties>
    <maven.compiler.release>25</maven.compiler.release>
</properties>
```

No additional dependency is required because Stream Gatherers are part of the standard `java.base` module.

No preview flags are required when using the finalized API in Java 24 or later.

For Java 22 and Java 23 preview versions, preview enablement was required.

#### 9.3 Migration Recommendation

Existing Stream pipelines do not need to be rewritten.

Adopt gatherers selectively when they make a transformation clearer or more reusable.

Recommended approach:

1. Identify stream transformations currently implemented using manual loops or intermediate collections.
2. Check whether a built-in gatherer can express the requirement.
3. Implement a custom gatherer only when built-in operations are insufficient.
4. Verify ordering, state management, and short-circuiting behaviour.
5. Test sequential and parallel execution separately if parallel support is implemented.
6. Benchmark against the existing implementation before adopting it for performance reasons.

### 10. Summary

Stream Gatherers extend the Java Stream API with support for custom intermediate operations.

The API introduces:

* `Stream.gather()` to apply a gatherer.
* `Gatherer<T, A, R>` to define custom transformations.
* `Gatherers` to provide built-in operations.
* `windowFixed()` and `windowSliding()` for window-based processing.
* `fold()` and `scan()` for aggregation.
* `mapConcurrent()` for bounded concurrent mapping using virtual threads.
* `andThen()` for composing gatherers.

For backend development, gatherers are particularly useful for batch transformations, rolling calculations, cumulative values, and custom event-sequence processing.

The API is finalized in Java 24 and available in Java 25 without preview flags. It is a useful extension to the Stream API, but should be applied selectively where it improves clarity, reuse, or processing requirements.

### 11. References

* [JEP 485 — Stream Gatherers](https://openjdk.org/jeps/485)
* [JEP 473 — Stream Gatherers (Second Preview)](https://openjdk.org/jeps/473)
* [JEP 461 — Stream Gatherers (Preview)](https://openjdk.org/jeps/461)
* [Java SE 25 — Stream Gatherers Guide](https://docs.oracle.com/en/java/javase/25/core/stream-gatherers.html)
* [Java SE 25 API — Gatherer](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Gatherer.html)
* [Java SE 25 API — Gatherers](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Gatherers.html)
* [Java SE 25 API — Gatherer.Integrator](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Gatherer.Integrator.html)
* [Java SE 25 API — Stream](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html)
