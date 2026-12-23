# \[Preview] Stable Values

**JEP:** 502\
**Status:** Preview\
**Introduced:** Java 25\
**Package:** `java.lang`

### 1. Overview

Stable Values introduce an API for holding values that are initialized at most once and never changed after successful initialization.

They combine two useful characteristics:

* **Lazy initialization:** The value can be created only when it is first needed.
* **Stability:** Once initialized, the value cannot be replaced.

This gives the JVM an opportunity to treat the initialized value like a constant and apply optimizations similar to those available for `final` fields.

Before Stable Values, developers commonly used synchronized methods, double-checked locking, or the initialization-on-demand holder pattern to implement lazy initialization safely.

Stable Values provide a standard API for this use case.

Typical applications include:

* Lazily initialized service components
* Logger instances
* Expensive configuration objects
* Immutable reference data
* Dependency graphs
* Lazily initialized collections
* Memoized computations over a known input range

### 2. Problem Statement

Consider a service that needs to initialize an expensive component only when it is first used.

A traditional implementation might look like this:

```
public class PaymentService {

    private PaymentConfiguration configuration;

    public synchronized PaymentConfiguration getConfiguration() {

        if (configuration == null) {
            configuration = loadConfiguration();
        }

        return configuration;
    }

    private PaymentConfiguration loadConfiguration() {
        // Expensive initialization
        return new PaymentConfiguration();
    }
}
```

This implementation has several limitations:

* Synchronization is required to prevent multiple initializations.
* Concurrent callers can contend for the synchronized method.
* The field cannot be declared `final`.
* The JVM cannot treat the field as a constant in the same way as a final field.
* The application must implement the lazy initialization mechanism itself.

Another common solution is double-checked locking, which requires additional complexity involving `volatile` and synchronization.

Stable Values provide a dedicated mechanism for safely initializing a value once and retaining it permanently.

### 3. What’s New in Java 25

Java 25 introduces Stable Values through JEP 502 as a preview API.

The primary API is:

```
java.lang.StableValue<T>
```

A `StableValue` is a holder whose contents can be set at most once.

Once successfully initialized, its contents cannot be replaced.

The main API operations are:

<table data-header-hidden><thead><tr><th width="215.5"></th><th></th></tr></thead><tbody><tr><td>API</td><td>Purpose</td></tr><tr><td><code>StableValue.of()</code></td><td>Creates an unset stable value</td></tr><tr><td><code>StableValue.of(value)</code></td><td>Creates a stable value that is already initialized</td></tr><tr><td><code>trySet(value)</code></td><td>Attempts to initialize the value; returns <code>false</code> if already set</td></tr><tr><td><code>setOrThrow(value)</code></td><td>Initializes the value or throws if already set</td></tr><tr><td><code>orElseSet(supplier)</code></td><td>Returns the value or lazily initializes it</td></tr><tr><td><code>orElse(value)</code></td><td>Returns the initialized value or a fallback</td></tr><tr><td><code>orElseThrow()</code></td><td>Returns the initialized value or throws</td></tr><tr><td><code>isSet()</code></td><td>Checks whether the value has been initialized</td></tr></tbody></table>

Stable Values also provide higher-level abstractions:

<table data-header-hidden><thead><tr><th width="261.5"></th><th></th></tr></thead><tbody><tr><td>Factory</td><td>Purpose</td></tr><tr><td><code>StableValue.supplier()</code></td><td>Creates a lazily initialized stable <code>Supplier</code></td></tr><tr><td><code>StableValue.function()</code></td><td>Creates a stable function for a predefined input set</td></tr><tr><td><code>StableValue.intFunction()</code></td><td>Creates a stable function for an integer range</td></tr><tr><td><code>StableValue.list()</code></td><td>Creates an unmodifiable list with lazy elements</td></tr><tr><td><code>StableValue.map()</code></td><td>Creates an unmodifiable map with lazy values</td></tr></tbody></table>

These abstractions are built on the same stable initialization mechanism.

### 4. How It Works

#### 4.1 Creating a Stable Value

Use `StableValue.of()` to create an initially unset stable value.

```
import java.lang.StableValue;

public class PaymentService {

    private final StableValue<PaymentConfiguration> configuration =
            StableValue.of();

}
```

At this point, the stable value does not contain a `PaymentConfiguration`.

The value can be initialized later using one of the supported initialization methods.

#### 4.2 Lazy Initialization with `orElseSet()`

The most common operation is `orElseSet()`.

It returns the existing value if already initialized. Otherwise, it invokes the supplied function, stores the result, and returns it.

```
import java.lang.StableValue;

public class PaymentService {

    private final StableValue<PaymentConfiguration> configuration =
            StableValue.of();

    public PaymentConfiguration getConfiguration() {

        return configuration.orElseSet(
                this::loadConfiguration
        );
    }

    private PaymentConfiguration loadConfiguration() {

        System.out.println("Loading payment configuration");

        return new PaymentConfiguration();
    }
}
```

The first successful call initializes the configuration.

Subsequent calls return the same instance without invoking `loadConfiguration()` again.

The important guarantees are:

* The supplier is invoked successfully at most once.
* Concurrent callers do not create multiple successfully initialized values.
* Once initialized, the contents cannot be replaced.
* The value is guaranteed to be initialized when `orElseSet()` returns successfully.

If the supplier throws an unchecked exception, the exception is propagated and the stable value remains unset. A later call can attempt initialization again.

#### 4.3 Thread-Safe Initialization

Stable Values handle concurrent initialization internally.

Consider multiple threads accessing the same service:

```
public class PaymentService {

    private final StableValue<PaymentConfiguration> configuration =
            StableValue.of();

    public PaymentConfiguration getConfiguration() {

        return configuration.orElseSet(() -> {

            System.out.println(
                    "Initializing on thread: "
                            + Thread.currentThread().threadId()
            );

            return new PaymentConfiguration();
        });
    }
}
```

Even if multiple threads call `getConfiguration()` simultaneously, only one supplier invocation can successfully initialize the stable value.

Other callers wait for initialization and observe the successfully initialized contents.

This removes the need to implement double-checked locking or explicit synchronization for this initialization pattern.

#### 4.4 Using `trySet()`

Use `trySet()` when the application already has a value and wants to attempt initialization.

```
StableValue<String> applicationName = StableValue.of();

boolean initialized = applicationName.trySet("Payment Service");

System.out.println(initialized);
System.out.println(applicationName.orElseThrow());
```

Output:

```
true
Payment Service
```

If another thread has already initialized the stable value, `trySet()` returns `false`.

```
boolean initializedAgain =
        applicationName.trySet("Another Service");
```

The existing value remains unchanged.

**Important:** `trySet()` does not prevent multiple threads from computing candidate values before attempting initialization.

For example, two threads might both execute `loadConfiguration()` and then race to call `trySet()`. Only one value is stored, but both computations may have happened.

Use `orElseSet()` when the computation itself must be performed at most once successfully.

#### 4.5 Using `setOrThrow()`

Use `setOrThrow()` when initialization must succeed exactly once and duplicate initialization should be treated as an error.

```
StableValue<String> applicationName = StableValue.of();

applicationName.setOrThrow("Payment Service");

System.out.println(applicationName.orElseThrow());
```

Calling `setOrThrow()` again throws `IllegalStateException`.

This is useful when the application controls the initialization lifecycle and wants duplicate initialization to be detected explicitly.

#### 4.6 Creating an Already Initialized Value

Use `StableValue.of(value)` when the contents are already available.

```
StableValue<String> applicationName =
        StableValue.of("Payment Service");

System.out.println(applicationName.orElseThrow());
```

This creates a stable value that is initialized immediately.

#### 4.7 Checking Initialization State

Use `isSet()` to check whether a value has been initialized.

```
if (configuration.isSet()) {
    return configuration.orElseThrow();
}

return configuration.orElseSet(this::loadConfiguration);
```

However, avoid treating `isSet()` followed by a separate initialization operation as an atomic check-and-set mechanism.

Another thread may initialize the value between those operations.

For lazy initialization, prefer `orElseSet()` directly.

### 5. Stable Supplier

A stable supplier provides a simpler way to represent a lazily initialized value.

Instead of maintaining a `StableValue` field and exposing an accessor method, use `StableValue.supplier()`.

```
import java.lang.StableValue;
import java.util.function.Supplier;

public class PaymentService {

    private final Supplier<PaymentConfiguration> configuration =
            StableValue.supplier(this::loadConfiguration);

    public void processPayment() {

        PaymentConfiguration config = configuration.get();

        // Use configuration
    }

    private PaymentConfiguration loadConfiguration() {
        return new PaymentConfiguration();
    }
}
```

The first call to `configuration.get()` computes and stores the value.

Subsequent calls return the same initialized value.

The supplier encapsulates the stable value, so callers do not need to manage its initialization state.

This is useful for:

* Logger instances
* Expensive service metadata
* Configuration objects
* Reusable immutable reference data

### 6. Stable Functions

Stable Values also support memoization through stable functions.

A stable function computes a result for an input and retains that result for subsequent calls with the same input.

#### 6.1 Stable Integer Function

Use `StableValue.intFunction()` when the supported input is an integer within a predefined range.

```
import java.lang.StableValue;
import java.util.function.IntFunction;

public class PowerOfTwo {

    private static final int SIZE = 10;

    private static final IntFunction<Integer> VALUES =
            StableValue.intFunction(
                    SIZE,
                    exponent -> 1 << exponent
            );

    public static int calculate(int exponent) {
        return VALUES.apply(exponent);
    }
}
```

The input range is from `0` to `SIZE - 1`.

The first call for a particular exponent computes and stores the result.

Subsequent calls for that exponent reuse the stored result.

For example:

```
int first = PowerOfTwo.calculate(4);
int second = PowerOfTwo.calculate(4);
```

Both calls return `16`, but the underlying computation is performed only once successfully for that input.

Calling the function outside its configured range results in an `IndexOutOfBoundsException`.

#### 6.2 Stable Function with a Predefined Input Set

Use `StableValue.function()` when the supported inputs are a known set rather than a continuous integer range.

```
import java.lang.StableValue;
import java.util.Set;
import java.util.function.Function;

public class LogCalculator {

    private static final Set<Integer> SUPPORTED_VALUES =
            Set.of(1, 2, 4, 8, 16, 32);

    private static final Function<Integer, Integer> LOG2 =
            StableValue.function(
                    SUPPORTED_VALUES,
                    value -> 31 - Integer.numberOfLeadingZeros(value)
            );

    public static int calculate(int value) {
        return LOG2.apply(value);
    }
}
```

Only inputs included in `SUPPORTED_VALUES` are supported.

The first call for each input computes and stores its result.

This is useful when:

* The input domain is known in advance.
* The same calculations are repeated.
* The results are stable for the lifetime of the application.

Unlike a general-purpose cache, the supported input set is fixed when the stable function is created.

### 7. Stable Collections

Stable Values can also be used to create unmodifiable collections whose elements are initialized lazily.

#### 7.1 Stable List

`StableValue.list()` creates an unmodifiable list backed by stable values.

Each element is computed when it is first accessed.

```
import java.lang.StableValue;
import java.util.List;

public class ProductRegistry {

    private static final int SIZE = 100;

    private static final List<Product> PRODUCTS =
            StableValue.list(
                    SIZE,
                    index -> loadProduct(index)
            );

    public static Product getProduct(int index) {
        return PRODUCTS.get(index);
    }

    private static Product loadProduct(int index) {
        return new Product(index);
    }
}
```

The list has a fixed size of 100.

However, its elements are initialized only when accessed.

For example:

```
Product first = PRODUCTS.get(0);
Product second = PRODUCTS.get(0);
```

The first access initializes the element. The second access retrieves the existing value.

The list structure is unmodifiable, and each element is stable after initialization.

#### 7.2 Stable Map

`StableValue.map()` creates an unmodifiable map whose keys are known when the map is created.

The values are computed lazily when their keys are accessed.

```
import java.lang.StableValue;
import java.util.Map;
import java.util.Set;

public class PaymentProviderRegistry {

    private static final Set<String> PROVIDER_NAMES =
            Set.of("BANK_A", "BANK_B", "BANK_C");

    private static final Map<String, PaymentProvider> PROVIDERS =
            StableValue.map(
                    PROVIDER_NAMES,
                    PaymentProviderRegistry::loadProvider
            );

    public static PaymentProvider getProvider(String name) {
        return PROVIDERS.get(name);
    }

    private static PaymentProvider loadProvider(String name) {
        return new PaymentProvider(name);
    }
}
```

The map's key set is fixed.

The first access to a supported key initializes its value. Subsequent accesses reuse the initialized value.

This is useful for registries where the supported keys are known but initializing every associated object immediately would be unnecessary.

### 8. Composing Stable Values

Stable Values can depend on other Stable Values.

This allows an application to initialize a dependency graph lazily.

Consider two components:

* `PaymentConfiguration`
* `PaymentService`, which depends on `PaymentConfiguration`

```
import java.lang.StableValue;
import java.util.function.Supplier;

public class ApplicationComponents {

    private static final Supplier<PaymentConfiguration> CONFIGURATION =
            StableValue.supplier(PaymentConfiguration::new);

    private static final Supplier<PaymentService> PAYMENT_SERVICE =
            StableValue.supplier(
                    () -> new PaymentService(CONFIGURATION.get())
            );

    public static PaymentConfiguration configuration() {
        return CONFIGURATION.get();
    }

    public static PaymentService paymentService() {
        return PAYMENT_SERVICE.get();
    }
}
```

Calling `paymentService()` initializes the service and its configuration dependency if they have not already been initialized.

The dependency is created only when needed.

This can reduce application startup work when some components are rarely used.

#### Circular Dependencies

Stable Values do not support circular initialization dependencies.

For example:

```
Component A
    |
    v
Component B
    |
    v
Component A
```

If initializing one stable value recursively attempts to initialize itself through a dependency cycle, an `IllegalStateException` is thrown.

Design dependency graphs to be acyclic.

### 9. Performance Benefits

The main performance opportunity comes from the JVM knowing that a stable value cannot change after initialization.

For a stable value stored in a constant reference, such as a `static final` field, the JVM may optimize subsequent reads by using the previously observed contents directly.

Potential optimizations include:

* Constant folding
* Reduced repeated field reads
* Improved inlining opportunities
* Simplification of code that depends on stable values

For example:

```
private static final StableValue<Integer> MAX_RETRIES =
        StableValue.of(3);
```

After initialization, the value cannot be replaced through the StableValue API.

The JVM may use this stability information when optimizing code.

**Important:** These are optimization opportunities, not performance guarantees. Actual results depend on the JVM implementation, execution profile, and application workload.

Stable Values should primarily be selected for their initialization and immutability semantics, not on the assumption that they will automatically make an application faster.

### 10. Practical Backend Use Cases

#### 10.1 Lazy Initialization of Service Components

Large backend applications may have components that are not required during every execution path.

Stable Suppliers can defer their creation until first use.

Examples:

* Reporting engine
* External integration client
* Complex document processor
* Specialized payment provider
* Expensive reference-data loader

This can reduce unnecessary initialization during application startup.

#### 10.2 Configuration and Reference Data

Applications often load reference data that remains unchanged during the application's lifetime.

Examples:

* Supported payment types
* Currency metadata
* Country codes
* Product categories
* Static validation rules

A stable value can hold a lazily loaded immutable configuration object.

Be careful with configuration that must support live refresh. Stable Values are unsuitable for values that need to be replaced at runtime.

#### 10.3 Provider Registries

A backend may support multiple external providers, but only a subset may be used during a particular application's lifetime.

A stable map can lazily initialize provider instances for a predefined set of provider identifiers.

This avoids initializing every provider eagerly.

#### 10.4 Expensive Calculations

Stable functions are useful when a bounded input domain is known and results are deterministic.

Examples:

* Predefined conversion factors
* Fixed lookup calculations
* Static rule evaluation
* Expensive metadata transformations

Avoid using Stable Functions as a replacement for a general-purpose cache when the input domain is dynamic or unbounded.

#### 10.5 Dependency Initialization

A component can depend on other lazily initialized components.

Stable Suppliers allow the dependency graph to be initialized on demand while ensuring each successfully initialized component is retained.

This is useful for application components that are expensive to construct but do not need dynamic replacement.

### 11. Stable Values vs Other Initialization Techniques

| Aspect                              | `final` field                                       | Synchronized lazy initialization     | Double-checked locking                          | Stable Values                               |
| ----------------------------------- | --------------------------------------------------- | ------------------------------------ | ----------------------------------------------- | ------------------------------------------- |
| Lazy initialization                 | No, normally initialized during construction        | Yes                                  | Yes                                             | Yes                                         |
| Thread safety                       | Depends on safe publication and object construction | Yes, when correctly implemented      | Yes, when correctly implemented with `volatile` | Built into the API                          |
| Value replacement                   | Not allowed for the field reference                 | Possible unless separately prevented | Possible unless separately prevented            | Not allowed after successful initialization |
| Initialization logic                | Constructor or initializer                          | Custom code                          | Custom code                                     | Standard JDK API                            |
| JVM constant optimization potential | Yes                                                 | Limited by mutable field semantics   | Limited by mutable field semantics              | Yes, after initialization                   |
| Implementation complexity           | Low                                                 | Medium                               | High                                            | Low                                         |

Stable Values are particularly useful when an object needs both lazy initialization and stable contents.

They are not a replacement for all caching strategies. A cache that supports expiration, eviction, refresh, or dynamic updates needs a different design.

### 12. Limitations and Considerations

#### 12.1 Preview Feature

Stable Values are a preview API in Java 25.

Their API and behavior may change in a future Java release.

Do not assume that the Java 25 preview API is permanent or source-compatible with later releases.

#### 12.2 Shallow Immutability

A StableValue guarantees that its contents reference cannot be replaced after initialization.

It does not make the referenced object immutable.

For example:

```
StableValue<List<String>> values =
        StableValue.of(new java.util.ArrayList<>());
```

The stable value cannot be changed to refer to another list, but the underlying list can still be modified.

Prefer immutable objects when stable values are shared across threads.

#### 12.3 Memory Retention

Once initialized, the contents remain strongly reachable through the StableValue.

There is no reset or removal operation.

This means Stable Values are not suitable for temporary objects that need to be discarded or replaced.

#### 12.4 Supplier Exceptions

If the supplier passed to `orElseSet()` throws an unchecked exception, the stable value remains unset.

A later call can attempt initialization again.

Therefore, the guarantee is at most one successful supplier invocation, not necessarily one invocation across all failed attempts.

#### 12.5 Circular Dependencies

Circular initialization dependencies result in `IllegalStateException`.

Keep dependency graphs acyclic.

#### 12.6 Not Serializable

Stable Values and the stable functional abstractions are not serializable.

Do not use them as a serialization or persistence mechanism.

#### 12.7 Arrays and Mutable Contents

For an array stored in a StableValue, the JVM treats the array reference as stable, not the individual array elements.

If stable elements are required, use a stable collection such as `StableValue.list()`.

#### 12.8 Not a General-Purpose Cache

Stable functions and collections are designed around a predefined input domain and values that remain valid permanently.

They do not provide:

* Expiration
* Eviction
* Cache invalidation
* Dynamic key registration
* Value refresh

Use a conventional cache when those capabilities are required.

### 13. Compatibility and Migration

#### Java Version

Stable Values are introduced in Java 25 as a preview feature through JEP 502.

Unlike features that went through several preview releases, Stable Values are in their first preview in Java 25.

| Java Version | Status        | Reference |
| ------------ | ------------- | --------- |
| Java 25      | First Preview | JEP 502   |

#### Maven Configuration

Because Stable Values are a preview API, preview features must be enabled during compilation and execution.

Configure the Maven Compiler Plugin:

```
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.14.1</version>
    <configuration>
        <release>25</release>
        <enablePreview>true</enablePreview>
    </configuration>
</plugin>
```

Run the application with:

```
java --enable-preview -jar application.jar
```

For direct compilation and execution:

```
javac --release 25 --enable-preview StableValueExample.java

java --enable-preview StableValueExample
```

The API is part of `java.base`; no additional Maven dependency is required.

### 14. Summary

Stable Values introduce a standard mechanism for lazy initialization with immutable contents.

They allow an application to defer expensive object creation until first use while guaranteeing that the successfully initialized value cannot be replaced.

The API also provides stable suppliers, functions, lists, and maps for more advanced lazy initialization and memoization scenarios.

For backend applications, Stable Values are particularly useful for service components, immutable configuration, provider registries, and predefined reference data.

**Key takeaway:** Use Stable Values when a value should be initialized lazily but remain unchanged for the rest of its lifetime. Use conventional caches or mutable state when values need refreshing, eviction, or replacement.

### 15. References

* [JEP 502 – Stable Values (Preview)](https://openjdk.org/jeps/502)
* [Java 25 API – StableValue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StableValue.html)
* [Oracle Java 25 – Stable Values Guide](https://docs.oracle.com/en/java/javase/25/core/lazy-constants.html)
* [Java 25 Preview Features](https://docs.oracle.com/en/java/javase/25/language/preview-language-and-vm-features.html)
