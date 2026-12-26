# Additional Concepts and Exam Topics

## Java SE 25 Certification – Additional Concepts and Exam Topics

### Overview

This page covers supplementary Java concepts and API details that complement the ten core learning domains for the Oracle Certified Professional: Java SE 25 Developer (1Z0-831) certification.

The purpose is to strengthen areas that may otherwise receive insufficient attention in the individual domain pages, especially:

* Java language features and compilation rules.
* Object lifecycle and memory management.
* Sequenced Collections.
* Java Platform Module System (JPMS).
* Service providers and deployment.
* Advanced Stream API concepts.
* Additional concurrency APIs.
* Java preview features and version awareness.

This page is a supplement to the core learning material, not a replacement for it.

**Study approach:** Understand the concepts, API contracts, compilation behaviour, runtime behaviour, and common edge cases. Refer to the dedicated Java 25 feature pages for detailed explanations of new Java 25 features.

***

## 1. Additional Java Language Concepts

### 1.1 Local Variable Type Inference – `var`

Java supports local variable type inference through the `var` keyword, introduced in Java 10.

The compiler determines the variable's type from its initializer at compile time. Java remains statically typed; `var` does not introduce dynamic typing.

```
var name = "Java";       // String
var count = 10;          // int
var price = 10.5;        // double
var numbers = new int[] {1, 2, 3}; // int[]
```

The inferred type cannot change after declaration.

```
var value = 10;
value = 20;       // Valid
value = "Java";   // Compilation error
```

#### Restrictions

`var` can be used for:

* Local variables with initializers.
* Index variables in enhanced `for` loops.
* Local variables declared in traditional `for` loops.
* Resource variables in try-with-resources.
* Lambda parameters when using `var` consistently for the lambda parameter list.

It cannot be used for:

* Fields.
* Method parameters.
* Method return types.
* Constructor parameters.
* Variables without an initializer.
* Variables initialized only with `null`.
* Multiple variables in a single declaration.

```
var first = 10, second = 20; // Compilation error

var result;                  // Compilation error
var object = null;           // Compilation error

var items = List.of("A", "B"); // Valid
```

#### `var` with lambda parameters

```
BiFunction<Integer, Integer, Integer> sum =
        (var a, var b) -> a + b;
```

You cannot mix explicitly typed parameters and `var` parameters in the same implicitly typed lambda parameter list.

```
// Compilation error
BiFunction<Integer, Integer, Integer> sum =
        (var a, b) -> a + b;
```

**Exam focus:** The inferred type is determined by the initializer, not by the value later assigned to the variable.

***

### 1.2 Unnamed Variables and Patterns

Java supports unnamed variables and patterns using the underscore character (`_`).

This allows a developer to indicate that a value is intentionally unused.

```
try {
    int result = Integer.parseInt("123");
} catch (NumberFormatException _) {
    System.out.println("Invalid number");
}
```

An unnamed variable:

* Does not have a usable identifier.
* Cannot be referenced in the code.
* Can communicate that a value is intentionally ignored.
* Can reduce unnecessary variable declarations.

#### Unnamed pattern variables

```
if (object instanceof String _) {
    System.out.println("Object is a String");
}
```

The pattern verifies the type without introducing a variable that needs to be used.

#### Unnamed variables in switch

```
switch (value) {
    case String _ -> System.out.println("String");
    case Integer i -> System.out.println(i);
    default -> System.out.println("Other");
}
```

**Exam focus:**

* `_` is not a general-purpose variable name.
* An unnamed variable cannot be referenced.
* Unnamed variables and patterns are useful when the type or pattern must be checked but the matched value is not required.

See the dedicated Java 25 feature page: Unnamed Variables and Patterns.

***

### 1.3 Object Lifecycle and Garbage Collection

Understanding object lifecycle is important for reasoning about memory usage and object reachability.

A typical object lifecycle includes:

1. Object allocation.
2. Initialization.
3. Object usage.
4. Loss of reachability.
5. Eligibility for garbage collection.
6. Memory reclamation by the garbage collector.

#### Object creation

```
Employee employee = new Employee();
```

The `new` expression creates an object and returns a reference to it.

#### Loss of reachability

```
Employee employee = new Employee();

employee = null;
```

If no other reachable reference points to the object, it becomes eligible for garbage collection.

Another example:

```
Employee first = new Employee();
Employee second = first;

first = null;
```

The object is still reachable through `second`.

#### Eligible does not mean immediately collected

An object becoming unreachable makes it eligible for garbage collection. It does not guarantee immediate collection.

The garbage collector determines when to reclaim memory.

```
System.gc();
```

This requests garbage collection but does not guarantee that collection will occur.

#### Circular references

Circular references do not prevent garbage collection when the entire object graph is unreachable.

```
class Node {
    Node next;
}

Node first = new Node();
Node second = new Node();

first.next = second;
second.next = first;

first = null;
second = null;
```

Both objects can become eligible for collection if no other reachable references point to them.

#### Common exam traps

* Setting a reference to `null` does not necessarily make the object eligible for collection.
* Multiple references may still point to the same object.
* Circular references are not automatically memory leaks.
* Garbage collection is not deterministic.
* `System.gc()` is only a request.
* Finalization is deprecated for removal and should not be relied upon for resource management.

***

### 1.4 Functional Interfaces

A functional interface is an interface with exactly one abstract method.

It can be implemented using a lambda expression or method reference.

```
@FunctionalInterface
interface Calculator {
    int calculate(int a, int b);
}
```

Usage:

```
Calculator addition = (a, b) -> a + b;

System.out.println(addition.calculate(10, 20));
```

#### Important rules

A functional interface can contain:

* One abstract method.
* Any number of default methods.
* Any number of static methods.
* Private instance or static methods.
* Methods that correspond to public methods of `Object` do not count as additional abstract methods for this purpose.

```
@FunctionalInterface
interface Processor {

    void process();

    default void validate() {
        System.out.println("Validate");
    }

    static void log() {
        System.out.println("Log");
    }

    private void internal() {
        System.out.println("Internal");
    }
}
```

The `@FunctionalInterface` annotation is optional, but the compiler validates the functional-interface contract when it is present.

#### Standard functional interfaces

| Interface           | Abstract method | Purpose                               |
| ------------------- | --------------- | ------------------------------------- |
| `Predicate<T>`      | `test(T)`       | Tests a condition                     |
| `Function<T,R>`     | `apply(T)`      | Transforms a value                    |
| `Consumer<T>`       | `accept(T)`     | Consumes a value                      |
| `Supplier<T>`       | `get()`         | Supplies a value                      |
| `UnaryOperator<T>`  | `apply(T)`      | Transforms a value into the same type |
| `BinaryOperator<T>` | `apply(T,T)`    | Combines two values of the same type  |

Primitive specializations include `IntPredicate`, `LongConsumer`, `DoubleSupplier`, `IntFunction`, and others.

**Exam focus:** Default and static methods do not violate the single abstract method requirement.

Refer to the Streams and Lambda Expressions learning page for functional programming and lambda details.

***

### 1.5 Interface Methods

Java interfaces support different method types.

| Method type | Characteristics                                                |
| ----------- | -------------------------------------------------------------- |
| Abstract    | Implicitly public; no implementation                           |
| Default     | Has an implementation and is inherited by implementing classes |
| Static      | Belongs to the interface; invoked using the interface name     |
| Private     | Used internally by other interface methods                     |

Example:

```
interface PaymentService {

    void pay();

    default void validate() {
        System.out.println("Validating payment");
        log();
    }

    static void info() {
        System.out.println("Payment service");
    }

    private void log() {
        System.out.println("Validation started");
    }
}
```

Usage:

```
class CardPayment implements PaymentService {

    @Override
    public void pay() {
        validate();
    }
}

PaymentService.info();
```

Important distinctions:

* Interface fields are implicitly `public static final`.
* Default methods can be overridden.
* Static interface methods are not inherited as instance methods by implementing classes.
* Private interface methods are not accessible from implementing classes.
* An implementing class must resolve conflicting inherited default methods when necessary.

***

## 2. Sequenced Collections

### 2.1 Introduction

Sequenced Collections were introduced in Java 21 through JEP 431.

Before Java 21, the Collections Framework had several interfaces with defined encounter order, such as `List`, `Deque`, and `LinkedHashSet`, but no common interface exposing consistent operations at both ends.

Java introduced three interfaces:

* `SequencedCollection`
* `SequencedSet`
* `SequencedMap`

These interfaces provide a consistent API for accessing, adding, removing, and reversing elements or mappings.

### 2.2 SequencedCollection

`SequencedCollection<E>` extends `Collection<E>`.

Important methods:

| Method          | Description                           |
| --------------- | ------------------------------------- |
| `addFirst(E)`   | Adds an element at the beginning      |
| `addLast(E)`    | Adds an element at the end            |
| `getFirst()`    | Retrieves the first element           |
| `getLast()`     | Retrieves the last element            |
| `removeFirst()` | Removes and returns the first element |
| `removeLast()`  | Removes and returns the last element  |
| `reversed()`    | Returns a reverse-ordered view        |

Example:

```
SequencedCollection<String> names =
        new ArrayList<>(List.of("Alice", "Bob", "Charlie"));

names.addFirst("John");
names.addLast("David");

System.out.println(names.getFirst()); // John
System.out.println(names.getLast());  // David

System.out.println(names.reversed());
```

The reversed collection is a view, not necessarily an independent copy. Changes to the underlying collection are reflected in the view.

### 2.3 SequencedSet

`SequencedSet<E>` extends both `Set<E>` and `SequencedCollection<E>`.

It maintains uniqueness while providing a defined encounter order.

Examples of implementations include:

* `LinkedHashSet`
* `SortedSet` implementations such as `TreeSet`

Important distinction:

A `LinkedHashSet` maintains insertion encounter order and supports repositioning through `addFirst()` and `addLast()`.

A sorted set determines order through comparison. Explicit positioning operations such as `addFirst()` and `addLast()` are unsupported and throw `UnsupportedOperationException`.

### 2.4 SequencedMap

`SequencedMap<K,V>` extends `Map<K,V>`.

It provides methods to work with mappings at both ends of the map's encounter order.

Important methods:

| Method                | Description                           |
| --------------------- | ------------------------------------- |
| `putFirst(K,V)`       | Places a mapping at the beginning     |
| `putLast(K,V)`        | Places a mapping at the end           |
| `firstEntry()`        | Retrieves the first mapping           |
| `lastEntry()`         | Retrieves the last mapping            |
| `pollFirstEntry()`    | Removes and returns the first mapping |
| `pollLastEntry()`     | Removes and returns the last mapping  |
| `reversed()`          | Returns a reverse-ordered view        |
| `sequencedKeySet()`   | Returns an ordered key-set view       |
| `sequencedValues()`   | Returns an ordered values view        |
| `sequencedEntrySet()` | Returns an ordered entry-set view     |

Example:

```
SequencedMap<Integer, String> employees =
        new LinkedHashMap<>();

employees.put(1, "Alice");
employees.put(2, "Bob");
employees.put(3, "Charlie");

employees.putFirst(4, "John");
employees.putLast(5, "David");

System.out.println(employees.firstEntry());
System.out.println(employees.lastEntry());

System.out.println(employees.reversed());
```

#### Exam considerations

* A sequenced collection has a defined encounter order.
* `reversed()` returns a reverse-ordered view.
* A reverse view is not necessarily a copy.
* A sequenced set still enforces uniqueness.
* Sorted collections determine their order through their comparator or natural ordering.
* Not every implementation supports explicit positioning at both ends.
* Unsupported operations may throw `UnsupportedOperationException`.

Official reference: [SequencedCollection API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/SequencedCollection.html), [SequencedMap API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/SequencedMap.html).

***

## 3. Java Platform Module System (JPMS)

### 3.1 Introduction

The Java Platform Module System was introduced in Java 9.

It allows applications to be divided into modules with explicit dependencies and package visibility.

A module provides:

* Strong encapsulation.
* Explicit dependencies.
* Controlled package exposure.
* Improved application modularity.
* Support for creating custom runtime images.

A module is typically described using a `module-info.java` file.

### 3.2 Module Declaration

Example:

```
module com.example.payment {
    requires java.sql;

    exports com.example.payment.api;
}
```

This declares:

* Module name: `com.example.payment`
* Dependency on `java.sql`
* Exported package: `com.example.payment.api`

Only exported packages are accessible to other modules through normal compile-time access.

### 3.3 Important Module Directives

| Directive             | Purpose                                                                  |
| --------------------- | ------------------------------------------------------------------------ |
| `requires`            | Declares a dependency on another module                                  |
| `requires transitive` | Makes a dependency readable to modules that depend on the current module |
| `requires static`     | Declares a dependency required at compile time but optional at runtime   |
| `exports`             | Makes a package accessible to other modules                              |
| `exports ... to`      | Exports a package to specific modules                                    |
| `opens`               | Allows reflective access to a package at runtime                         |
| `opens ... to`        | Opens a package to specific modules                                      |
| `uses`                | Declares a service consumed by the module                                |
| `provides ... with`   | Declares a service implementation provided by the module                 |

#### `exports` versus `opens`

`exports` provides normal access to public types in a package.

`opens` allows deep reflection into the package at runtime, subject to module access rules.

Example:

```
module com.example.payment {
    exports com.example.payment.api;

    opens com.example.payment.internal;
}
```

The internal package is open for reflective access but is not exported for normal compile-time access.

### 3.4 Module Readability and Accessibility

Module readability and package accessibility are different concepts.

For one module to access a public type in another module:

1. The consuming module must read the provider module.
2. The provider module must export the relevant package to the consumer.
3. The type and member must have suitable accessibility.

A `requires` directive establishes a readability relationship. It does not automatically export all packages of the required module.

### 3.5 Transitive Dependencies

Consider three modules:

* `com.example.core`
* `com.example.payment`
* `com.example.application`

The payment module depends on the core module.

```
module com.example.payment {
    requires transitive com.example.core;

    exports com.example.payment.api;
}
```

If the application module requires the payment module, it also reads the core module through the transitive dependency.

```
module com.example.application {
    requires com.example.payment;
}
```

Without `transitive`, the application module would need to declare its own dependency on `com.example.core` if it directly uses types from that module.

### 3.6 Static Dependencies

```
module com.example.payment {
    requires static com.example.optional;
}
```

A static dependency is required during compilation but is optional at runtime.

This is useful for optional compile-time integrations and annotation processors, depending on the design.

### 3.7 Qualified Exports and Opens

A package can be exposed to selected modules.

```
module com.example.payment {
    exports com.example.payment.api
        to com.example.application;
}
```

Only the specified target module receives access through this export.

Similarly:

```
opens com.example.payment.internal
    to com.example.framework;
```

This permits reflective access for the specified module.

### 3.8 Automatic Modules and Unnamed Modules

#### Named modules

A named module has an explicit module descriptor or is derived from a modular JAR.

#### Automatic modules

A non-modular JAR placed on the module path can be treated as an automatic module.

Its module name is derived from its JAR filename or an `Automatic-Module-Name` manifest entry.

Automatic modules:

* Read all other named modules.
* Export all their packages.
* Provide a migration mechanism for libraries that have not yet been modularized.

#### Unnamed module

Classes loaded from the classpath belong to an unnamed module associated with their class loader.

The unnamed module reads all modules in the module graph, but named modules do not automatically read the unnamed module.

**Exam focus:** Classpath and module path have different resolution and encapsulation behaviour.

### 3.9 Service Provider Mechanism

JPMS supports service-oriented modular applications.

A service consumer declares `uses`.

A service provider declares `provides ... with`.

Consumer module:

```
module com.example.application {
    requires com.example.payment.api;

    uses com.example.payment.api.PaymentProcessor;
}
```

Provider module:

```
module com.example.payment.card {
    requires com.example.payment.api;

    provides com.example.payment.api.PaymentProcessor
        with com.example.payment.card.CardPaymentProcessor;
}
```

Service implementation:

```
public class CardPaymentProcessor
        implements PaymentProcessor {

    @Override
    public void process() {
        System.out.println("Processing card payment");
    }
}
```

Consumer code:

```
ServiceLoader<PaymentProcessor> loader =
        ServiceLoader.load(PaymentProcessor.class);

for (PaymentProcessor processor : loader) {
    processor.process();
}
```

`ServiceLoader` locates and loads service providers.

It supports both modular service declarations and classpath-based provider configuration.

### 3.10 Classpath versus Module Path

| Aspect                | Classpath                       | Module path                               |
| --------------------- | ------------------------------- | ----------------------------------------- |
| Module model          | Unnamed module                  | Named and automatic modules               |
| Descriptor            | Not required                    | Modular JARs contain `module-info.class`  |
| Encapsulation         | Traditional package access      | Strong encapsulation                      |
| Dependencies          | Classpath configuration         | Module dependency graph                   |
| Package visibility    | Traditional classpath behaviour | Controlled through exports and opens      |
| Service configuration | `META-INF/services`             | Module `uses` and `provides` declarations |

### 3.11 Creating Runtime Images with `jlink`

`jlink` creates a custom runtime image containing selected modules and their dependencies.

Example:

```
jlink \
  --module-path "$JAVA_HOME/jmods:mods" \
  --add-modules com.example.application \
  --output custom-runtime
```

The resulting image contains a runtime tailored to the selected module graph.

Important distinctions:

* `javac` compiles Java source files.
* `jar` packages classes and resources into JAR files.
* `java` launches applications.
* `jlink` creates custom runtime images.
* `jpackage` packages applications for distribution.

### 3.12 Packaging and Deployment Commands

| Command    | Purpose                                  |
| ---------- | ---------------------------------------- |
| `javac`    | Compiles Java source                     |
| `java`     | Launches Java applications               |
| `jar`      | Creates and manipulates JAR files        |
| `jmod`     | Creates and manipulates JMOD files       |
| `jdeps`    | Analyzes module and package dependencies |
| `jlink`    | Creates custom runtime images            |
| `jpackage` | Creates installable application packages |

**Exam focus:** Understand which command performs compilation, packaging, dependency analysis, launching, or runtime-image creation.

***

## 4. Additional Java 25 Launch and Module Features

Java 25 includes several language and launch enhancements that simplify application development.

These are already explained in detail in the Java 25 Features guide. This section identifies their relevance to certification preparation.

### 4.1 Compact Source Files and Instance Main Methods

Java 25 finalizes compact source files and instance main methods.

Traditional Java programs generally use a class declaration and a static main method.

Java 25 allows simpler source code for beginner-friendly and small applications.

Refer to: **Java 25 Features – Compact Source Files and Instance Main Methods**.

Exam focus:

* Recognize supported main method forms.
* Understand the difference between static and instance main methods.
* Understand the role of compact source files.
* Know how the launcher identifies an entry point.

### 4.2 Module Import Declarations

Java 25 finalizes module import declarations.

They allow a source file to import the exported packages of a module without writing individual package imports.

Refer to: **Java 25 Features – Module Import Declarations**.

Exam focus:

* Understand module imports versus ordinary imports.
* Know that module accessibility rules still apply.
* Understand the relationship between module readability and package exports.

### 4.3 Multi-File Source-Code Programs

Java supports launching multi-file source-code programs directly through the source-file launcher.

This simplifies execution of small applications that contain multiple source files.

Refer to: **Java 25 Features – Launch Multi-File Source-Code Programs**.

Exam focus:

* Understand source-file launch mode.
* Distinguish source-file execution from normal compilation.
* Understand how source dependencies are resolved.

***

## 5. Additional Stream API Concepts

### 5.1 Primitive Streams

Java provides specialized stream types for primitive values:

* `IntStream`
* `LongStream`
* `DoubleStream`

These avoid unnecessary boxing and unboxing when processing primitive data.

Example:

```
int sum = IntStream.rangeClosed(1, 5)
        .sum();

System.out.println(sum); // 15
```

Important methods include:

| Method                | Description                                                   |
| --------------------- | ------------------------------------------------------------- |
| `range()`             | Generates values from start inclusive to end exclusive        |
| `rangeClosed()`       | Generates values from start inclusive to end inclusive        |
| `sum()`               | Calculates the sum                                            |
| `average()`           | Returns an `OptionalDouble`                                   |
| `min()`               | Returns an `OptionalInt`, `OptionalLong`, or `OptionalDouble` |
| `max()`               | Returns an optional primitive result                          |
| `summaryStatistics()` | Returns aggregate statistics                                  |
| `boxed()`             | Converts primitive values to wrapper objects                  |

Example:

```
OptionalDouble average =
        IntStream.of(10, 20, 30)
                .average();

average.ifPresent(System.out::println);
```

#### Mapping between object and primitive streams

```
int total = Stream.of("10", "20", "30")
        .mapToInt(Integer::parseInt)
        .sum();
```

The primitive stream can be converted back to an object stream:

```
Stream<Integer> values =
        IntStream.rangeClosed(1, 5)
                .boxed();
```

### 5.2 Stream Concatenation

`Stream.concat()` combines two streams into one stream.

```
Stream<String> first =
        Stream.of("A", "B");

Stream<String> second =
        Stream.of("C", "D");

Stream<String> combined =
        Stream.concat(first, second);

combined.forEach(System.out::println);
```

The resulting stream preserves the encounter order of the first stream followed by the second stream.

Streams are single-use. Do not attempt to reuse either source stream after consumption.

### 5.3 Reduction Operations

Reduction combines stream elements into a single result.

The `reduce()` method supports reduction using an accumulator.

```
int result = Stream.of(10, 20, 30)
        .reduce(0, Integer::sum);
```

Overloads include:

* `reduce(BinaryOperator<T>)`
* `reduce(T identity, BinaryOperator<T>)`
* `reduce(U identity, BiFunction<U,? super T,U>, BinaryOperator<U>)`

Important concepts:

* Identity represents the initial value.
* Accumulator combines the current result with the next element.
* The combiner merges partial results, especially in parallel processing.
* Correct parallel reductions require associative operations and a suitable identity.

### 5.4 Grouping and Partitioning

`Collectors.groupingBy()` groups elements based on a classification function.

```
Map<Integer, List<String>> grouped =
        Stream.of("Java", "Go", "Python", "C")
                .collect(Collectors.groupingBy(String::length));
```

`Collectors.partitioningBy()` divides elements into two groups based on a predicate.

```
Map<Boolean, List<Integer>> partitioned =
        Stream.of(1, 2, 3, 4, 5, 6)
                .collect(Collectors.partitioningBy(n -> n % 2 == 0));
```

The resulting map has keys `true` and `false`.

Important distinction:

* `groupingBy()` can produce multiple groups.
* `partitioningBy()` always partitions based on a Boolean predicate.

### 5.5 Stream Gatherers

Stream Gatherers were finalized in Java 24 and are available in Java 25.

A gatherer is a custom intermediate stream operation. It can transform, buffer, group, or otherwise process input elements before passing results downstream.

Example using a built-in gatherer:

```
List<List<Integer>> batches =
        IntStream.rangeClosed(1, 10)
                .boxed()
                .gather(Gatherers.windowFixed(3))
                .toList();
```

The output consists of batches of up to three elements.

The final batch may contain fewer elements.

Common built-in gatherers include:

* `windowFixed()`
* `windowSliding()`
* `fold()`
* `scan()`
* `mapConcurrent()`

A custom gatherer can define:

* An initializer.
* An integrator.
* An optional combiner.
* An optional finisher.

Refer to the dedicated Java 25 feature page for detailed implementation examples.

**Exam focus:**

* A gatherer is an intermediate operation.
* It is not a terminal operation.
* It can be stateful.
* It can produce a different number of output elements than input elements.
* Parallelization depends on the gatherer's combiner.

***

## 6. Additional Concurrency Concepts

### 6.1 Scoped Values

Scoped Values were finalized in Java 25.

They provide a mechanism for sharing immutable data with methods called within a bounded execution scope, without passing the value explicitly through every method parameter.

Example:

```
private static final ScopedValue<String> USER =
        ScopedValue.newInstance();

public static void main(String[] args) {

    ScopedValue.where(USER, "Alice")
            .run(() -> processRequest());
}

static void processRequest() {
    System.out.println(USER.get());
}
```

The bound value is available during the dynamic scope of the `run()` operation.

After the scope completes, the binding is no longer available.

Important characteristics:

* A scoped value is bound for a bounded execution scope.
* Bindings can be nested.
* An inner scope can rebind the same scoped value.
* The value is immutable as a binding; the object referenced by the value is not automatically immutable.
* Access is restricted to code that has access to the `ScopedValue` key.
* Scoped Values are designed to work well with structured concurrency.

#### ScopedValue versus ThreadLocal

| Aspect       | ScopedValue                         | ThreadLocal                                         |
| ------------ | ----------------------------------- | --------------------------------------------------- |
| Lifetime     | Bounded dynamic scope               | Associated with thread until removed or thread ends |
| Mutation     | Binding is immutable within a scope | Value can be changed                                |
| Data sharing | One-way contextual sharing          | Thread-associated storage                           |
| Cleanup      | Binding ends with scope             | Requires lifecycle management                       |
| Typical use  | Request context and contextual data | Thread-specific mutable state                       |

### 6.2 Virtual Threads

Virtual threads are lightweight threads managed by the Java runtime.

They are particularly useful for applications that perform large numbers of concurrent tasks involving blocking operations.

Example:

```
Thread thread = Thread.startVirtualThread(() -> {
    System.out.println("Running in virtual thread");
});
```

An executor can create a virtual thread per task:

```
try (var executor =
        Executors.newVirtualThreadPerTaskExecutor()) {

    executor.submit(() -> processRequest());
}
```

Important points:

* Virtual threads are not a replacement for CPU parallelism.
* They are especially useful for high-concurrency, blocking workloads.
* They should not normally be pooled like platform threads.
* They do not make CPU-intensive operations inherently faster.
* Java 24 changed monitor-related pinning behaviour through JEP 491.

Refer to the Java 25 feature page: Virtual Threads without Pinning.

### 6.3 Parallel Streams

Parallel streams divide processing into multiple tasks that can execute concurrently.

```
long count = numbers.parallelStream()
        .filter(n -> n > 100)
        .count();
```

Important considerations:

* Parallel execution does not guarantee better performance.
* Encounter order may affect operations and results.
* Shared mutable state can introduce race conditions.
* Reduction functions must satisfy the required contracts.
* Parallel streams commonly use the Fork/Join common pool.
* Blocking operations may reduce parallel-stream efficiency.

Example of unsafe shared mutable state:

```
List<Integer> results = new ArrayList<>();

numbers.parallelStream()
        .forEach(results::add);
```

This is unsafe because `ArrayList` is not thread-safe.

A safer alternative is to use a collector:

```
List<Integer> results =
        numbers.parallelStream()
                .filter(n -> n > 100)
                .toList();
```

***

## 7. Java Preview Features and Version Awareness

Java features can be finalized, preview, or incubating.

Understanding these statuses is important when studying Java 25.

### 7.1 Finalized Features

A finalized feature is part of the standard Java platform and does not require preview flags.

Examples relevant to Java 25:

* Flexible Constructor Bodies.
* Module Import Declarations.
* Compact Source Files and Instance Main Methods.
* Scoped Values.
* Stream Gatherers.

### 7.2 Preview Features

Preview features are made available for evaluation before finalization.

They may change or be removed in a future release.

For Java 25, primitive types in patterns are a preview feature.

Preview features require explicit enablement.

Compilation:

```
javac --release 25 --enable-preview Example.java
```

Execution:

```
java --enable-preview Example
```

The compiler and runtime must support the preview feature for the corresponding release.

**Important:** Preview features are tied to a specific Java release. Code compiled using a preview feature from one release cannot simply be treated as ordinary finalized code in a later release.

### 7.3 Incubating Features

Incubating APIs are experimental APIs that are not yet finalized.

They are typically exposed through incubator modules and may require module-related configuration.

Do not confuse incubating APIs with preview language features.

### 7.4 Certification Study Guidance

For each Java 25 feature, know:

* Whether it is finalized, preview, or incubating.
* The Java release in which it was introduced.
* Whether special compiler or runtime flags are required.
* Its syntax and API contract.
* Its limitations and compatibility considerations.

Use the Java 25 Features overview page to navigate to detailed feature explanations.

***

## 8. Cross-Domain Exam Considerations

The following concepts are useful across multiple certification domains.

### 8.1 Compilation-Time versus Runtime Behaviour

Always distinguish between:

* Compilation errors.
* Runtime exceptions.
* Valid compilation with unexpected output.
* Valid code with unspecified behaviour.

An exam question may ask whether code compiles before asking what it prints.

### 8.2 Reference Equality versus Object Equality

```
String first = new String("Java");
String second = new String("Java");

System.out.println(first == second);      // false
System.out.println(first.equals(second)); // true
```

`==` compares references for objects, while `equals()` compares logical equality when appropriately implemented.

### 8.3 Overloading versus Overriding

Overloading is resolved at compile time using the declared types and overload-resolution rules.

Overriding uses runtime dispatch for instance methods.

Static methods are hidden, not overridden.

### 8.4 Mutable Objects and Collection Keys

Objects used as keys in hash-based collections should not have their equality or hash-code-relevant state changed while stored in the collection.

Changing such state can make an entry difficult to locate.

### 8.5 Immutable versus Unmodifiable Collections

These concepts are different.

* An immutable collection does not allow its state to change.
* An unmodifiable view prevents modification through that particular reference but can still reflect changes made through the backing collection.
* Unmodifiable collections do not necessarily make their contained elements immutable.

Refer to the Arrays and Collections learning page for detailed examples.

### 8.6 Checked Exceptions and Resource Management

Try-with-resources automatically closes resources implementing `AutoCloseable`.

When both the try block and resource closing throw exceptions, the primary exception and suppressed exceptions are handled differently.

Refer to the Exception Handling and I/O learning pages for the complete rules.

***

## 9. Recommended Revision Checklist

Use this checklist to confirm that the supplementary topics are understood.

### Language and Object Concepts

* Explain local variable type inference and `var` restrictions.
* Explain unnamed variables and patterns.
* Understand object reachability and garbage collection eligibility.
* Identify functional interfaces.
* Understand interface default, static, and private methods.

### Collections

* Explain the Sequenced Collections hierarchy.
* Identify the methods provided by `SequencedCollection`.
* Explain `SequencedSet` and `SequencedMap`.
* Understand reverse-ordered views.
* Identify unsupported operations in sorted collections.

### Modules and Deployment

* Understand module declarations.
* Distinguish `exports` and `opens`.
* Understand module readability.
* Explain `requires transitive` and `requires static`.
* Understand automatic and unnamed modules.
* Understand `uses` and `provides`.
* Explain `ServiceLoader`.
* Distinguish classpath and module path.
* Understand `jlink` and `jpackage`.

### Streams

* Understand primitive streams.
* Use `range()` and `rangeClosed()`.
* Understand `reduce()` overloads.
* Distinguish grouping and partitioning.
* Understand stream concatenation.
* Understand Stream Gatherers and their role.

### Concurrency

* Explain Scoped Values.
* Compare Scoped Values with ThreadLocal.
* Understand virtual thread use cases.
* Explain parallel stream behaviour and limitations.

### Java 25 Version Awareness

* Distinguish finalized and preview features.
* Understand preview compiler and runtime flags.
* Identify Java 25 feature changes relevant to the certification.

***

**Note:** This page supplements the ten core learning domains. It does not replace the detailed explanations in those pages. Any topic already covered in depth should be revised from its original domain page, using this page as a cross-reference.
