# Scoped Values

**JEP:** 506\
**Status:** Final\
**Introduced:** Java 20 (Incubator)\
**Preview history:** Java 21–24\
**Finalized:** Java 25\
**Package:** `java.lang`

### 1. Overview

Scoped Values introduce a safer and more structured way to share data across method calls without explicitly passing it through every method parameter.

They are designed for scenarios where a caller needs to make contextual data available to methods further down the call chain. Examples include:

* Authenticated user or security context
* Tenant information
* Correlation and trace identifiers
* Request metadata
* Locale or regional settings

Before Scoped Values, developers commonly used `ThreadLocal` for this purpose. However, `ThreadLocal` allows values to be changed by any code with access to it and can retain values beyond the intended operation unless explicitly cleaned up.

Scoped Values address these problems by associating a value with a bounded execution scope. The value is available while that scope is executing and is automatically restored or unbound when the scope completes.

### 2. Problem Statement

Consider a backend request that needs to access the authenticated user's identity at multiple levels:

```
public void processRequest(User user) {
    validateRequest(user);
}

private void validateRequest(User user) {
    authorizationService.checkPermissions(user);
}

private void checkPermissions(User user) {
    auditService.recordAccess(user);
}
```

The user information must be passed through methods that may not need it directly.

As an application grows, this creates several problems:

* Methods accumulate parameters that are only forwarded to other methods.
* Shared contextual information becomes coupled to method signatures.
* Refactoring becomes harder when additional context needs to be propagated.
* Asynchronous execution requires additional mechanisms to propagate context.

A common alternative is `ThreadLocal`:

```
private static final ThreadLocal<String> USER_ID =
        new ThreadLocal<>();

public void processRequest(String userId) {
    try {
        USER_ID.set(userId);
        validateRequest();
    } finally {
        USER_ID.remove();
    }
}
```

Although this avoids passing parameters, it introduces lifecycle and cleanup responsibilities. Forgetting to call `remove()` can cause context to remain associated with a reused thread in a thread pool.

Scoped Values provide a bounded alternative for one-way context propagation.

### 3. What’s New in Java 25

Java 25 finalizes Scoped Values through JEP 506.

The central API is:

```
ScopedValue<T>
```

A scoped value acts like an implicit method parameter. A caller establishes a binding, and methods executed within that scope can access the value through the scoped value key.

The primary operations are:

| API                             | Purpose                                        |
| ------------------------------- | ---------------------------------------------- |
| `ScopedValue.newInstance()`     | Creates a new scoped value key                 |
| `ScopedValue.where(key, value)` | Creates a binding carrier                      |
| `Carrier.run()`                 | Executes an operation with the binding         |
| `Carrier.call()`                | Executes an operation and returns a result     |
| `get()`                         | Reads the currently bound value                |
| `isBound()`                     | Checks whether a value is bound                |
| `orElse(value)`                 | Returns the bound value or a fallback          |
| `orElseThrow(supplier)`         | Returns the bound value or throws an exception |

The API is part of `java.base`, so no additional dependency is required.

### 4. How It Works

#### 4.1 Creating a Scoped Value

Create a scoped value using `ScopedValue.newInstance()`.

```
import java.lang.ScopedValue;

public class RequestContext {

    public static final ScopedValue<String> USER_ID =
            ScopedValue.newInstance();
}
```

The scoped value is initially unbound.

It acts as a key through which code with access to the key can retrieve the value associated with the current execution scope.

In production code, keep scoped value keys appropriately encapsulated. A `private static final` field is preferable when access should be restricted to one class or its nest.

#### 4.2 Binding a Value with `where()` and `run()`

Use `ScopedValue.where()` to create a binding and `run()` to execute an operation within that binding.

```
public class Application {

    private static final ScopedValue<String> USER_ID =
            ScopedValue.newInstance();

    public static void main(String[] args) {

        ScopedValue.where(USER_ID, "user-101")
                .run(() -> processRequest());

    }

    private static void processRequest() {
        System.out.println("Processing request for: " + USER_ID.get());
    }
}
```

Output:

```
Processing request for: user-101
```

The value is available during the execution of `processRequest()` and any methods it invokes.

When the operation completes, the binding is automatically removed or restored to its previous value.

This happens whether the operation completes normally or throws an exception.

#### 4.3 Returning a Result with `call()`

Use `call()` when the scoped operation needs to return a result.

```
private static final ScopedValue<String> TENANT_ID =
        ScopedValue.newInstance();

public static void main(String[] args) {

    String result = ScopedValue.where(TENANT_ID, "tenant-101")
            .call(() -> loadTenantConfiguration());

    System.out.println(result);
}

private static String loadTenantConfiguration() {
    return "Configuration for " + TENANT_ID.get();
}
```

The `call()` operation returns the result produced by the supplied operation.

Unlike `run()`, it supports checked exceptions through `ScopedValue.CallableOp`.

#### 4.4 Reading a Scoped Value

Use `get()` to retrieve the current binding.

```
String tenantId = TENANT_ID.get();
```

If the scoped value is not bound in the current thread, `get()` throws `NoSuchElementException`.

Use `isBound()` when the binding is optional:

```
if (TENANT_ID.isBound()) {
    System.out.println(TENANT_ID.get());
}
```

Alternatively, use `orElse()`:

```
String tenantId = TENANT_ID.orElse("default-tenant");
```

Or require a binding and provide a meaningful exception:

```
String tenantId = TENANT_ID.orElseThrow(
        () -> new IllegalStateException("Tenant context is missing")
);
```

In Java 25, `orElse(null)` is not allowed. Passing `null` to `orElse()` results in `NullPointerException`.

#### 4.5 Multiple Scoped Values

A single operation can have multiple scoped values.

Use the fluent `where()` API to accumulate bindings:

```
private static final ScopedValue<String> USER_ID =
        ScopedValue.newInstance();

private static final ScopedValue<String> TENANT_ID =
        ScopedValue.newInstance();

public static void process() {

    ScopedValue.where(USER_ID, "user-101")
            .where(TENANT_ID, "tenant-101")
            .run(() -> executeBusinessOperation());

}

private static void executeBusinessOperation() {

    System.out.println("User: " + USER_ID.get());
    System.out.println("Tenant: " + TENANT_ID.get());
}
```

`where()` returns a new `ScopedValue.Carrier`. The carrier is immutable and thread-safe; chaining another `where()` creates a new carrier rather than modifying the existing one.

This makes it convenient to establish a complete request context before executing business logic.

#### 4.6 Nested Scopes and Rebinding

Scoped Values support rebinding within nested scopes.

A nested scope can temporarily override an existing binding. When the nested operation completes, the previous binding is restored.

```
private static final ScopedValue<String> USER_ID =
        ScopedValue.newInstance();

public static void main(String[] args) {

    ScopedValue.where(USER_ID, "user-101").run(() -> {

        System.out.println(USER_ID.get());

        ScopedValue.where(USER_ID, "admin-101").run(() -> {
            System.out.println(USER_ID.get());
        });

        System.out.println(USER_ID.get());
    });
}
```

Output:

```
user-101
admin-101
user-101
```

This is useful when a nested operation needs a different contextual identity or execution context without permanently changing the caller's binding.

### 5. Practical Backend Use Cases

#### 5.1 Request Context Propagation

A backend application often needs request metadata across multiple service layers.

For example:

* Request ID
* Authenticated user ID
* Tenant ID
* Client application
* Request origin

Instead of passing these values through every method, establish them at the request boundary.

```
public final class RequestContext {

    private RequestContext() {
    }

    public static final ScopedValue<String> REQUEST_ID =
            ScopedValue.newInstance();

    public static final ScopedValue<String> TENANT_ID =
            ScopedValue.newInstance();

    public static final ScopedValue<String> USER_ID =
            ScopedValue.newInstance();
}
```

At the application boundary:

```
public void handleRequest(
        String requestId,
        String tenantId,
        String userId) {

    ScopedValue.where(RequestContext.REQUEST_ID, requestId)
            .where(RequestContext.TENANT_ID, tenantId)
            .where(RequestContext.USER_ID, userId)
            .run(() -> paymentService.process());
}
```

A downstream service can access the context:

```
public void process() {

    String requestId = RequestContext.REQUEST_ID.get();
    String tenantId = RequestContext.TENANT_ID.get();
    String userId = RequestContext.USER_ID.get();

    // Execute business logic
}
```

This keeps contextual metadata out of method signatures when it is not part of the business operation's explicit input.

**Important:** This example demonstrates the Java API, not automatic integration with Spring MVC, Spring Security, Micrometer, or an HTTP server. An application must explicitly establish the bindings at the appropriate request boundary.

#### 5.2 Security Context Propagation

An authenticated principal can be made available to downstream operations.

```
private static final ScopedValue<String> AUTHENTICATED_USER =
        ScopedValue.newInstance();

public void executeAs(String userId) {

    ScopedValue.where(AUTHENTICATED_USER, userId)
            .run(() -> paymentService.executePayment());
}

public void executePayment() {

    String userId = AUTHENTICATED_USER.get();

    // Apply business authorization rules
}
```

This can reduce the need to pass the same identity through multiple internal methods.

However, a scoped value is not an authentication or authorization mechanism by itself. The application must still validate credentials, enforce access control, and protect access to the scoped value key.

#### 5.3 Multi-Tenant Applications

In multi-tenant services, tenant information is frequently needed by repositories, database routing logic, and business services.

```
private static final ScopedValue<String> CURRENT_TENANT =
        ScopedValue.newInstance();

public void processTenantRequest(String tenantId) {

    ScopedValue.where(CURRENT_TENANT, tenantId)
            .run(() -> orderService.processOrders());
}

public void processOrders() {

    String tenantId = CURRENT_TENANT.get();

    // Resolve tenant-specific configuration or data access
}
```

This is useful when tenant context is cross-cutting and does not need to be included in every method signature.

Tenant isolation must still be enforced by the data-access and authorization layers. Scoped Values do not provide database isolation automatically.

#### 5.4 Context Propagation with Structured Concurrency

Scoped Values can share bindings with child threads created through `StructuredTaskScope`.

This is particularly useful when a request is decomposed into concurrent operations that need the same contextual information.

```
private static final ScopedValue<String> REQUEST_ID =
        ScopedValue.newInstance();

public void processRequest(String requestId) {

    ScopedValue.where(REQUEST_ID, requestId).run(() -> {

        try (var scope = StructuredTaskScope.open()) {

            scope.fork(() -> loadAccounts());
            scope.fork(() -> loadTransactions());

            scope.join();
        }
    });
}
```

The scoped value binding is captured when the structured task scope is created and inherited by tasks forked through that scope.

This allows child tasks to access the same request ID without explicitly passing it to each task.

**Note:** `StructuredTaskScope` is a preview API in Java 25 (JEP 505). This example therefore requires preview features to be enabled for compilation and execution. Scoped Values themselves are final in Java 25 and do not require preview flags.

Do not assume that bindings are automatically inherited by arbitrary threads, executor tasks, or unrelated asynchronous frameworks. The documented inheritance mechanism is for structured concurrency.

### 6. Scoped Values vs ThreadLocal

Both APIs allow data to be accessed across method calls without passing it through method parameters. Their lifecycle and usage models are different.

| Aspect            | ThreadLocal                                                                    | ScopedValue                                                                       |
| ----------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| Binding lifecycle | Can remain associated with a thread until removed or the thread ends           | Limited to a bounded execution scope                                              |
| Value mutation    | Supports `set()` and `remove()`                                                | Binding is established through a carrier; no equivalent mutable `set()` operation |
| Cleanup           | Usually requires explicit cleanup                                              | Automatically restored or unbound when the operation completes                    |
| Nested context    | Requires manual management                                                     | Supports nested rebinding                                                         |
| Data propagation  | Thread-local to the current thread; inheritance requires additional mechanisms | Supports inheritance through structured task scopes                               |
| Intended usage    | Per-thread mutable state                                                       | One-way contextual data sharing                                                   |
| Virtual threads   | Thread-local values can increase per-thread memory usage                       | Designed to work efficiently with virtual threads                                 |

#### When to Use Scoped Values

Prefer Scoped Values when:

* Data is established by a caller and read by downstream methods.
* The data should remain available only during a bounded operation.
* The value is contextual metadata rather than mutable per-thread state.
* Context needs to be shared with structured child tasks.

#### When ThreadLocal Is Still Appropriate

ThreadLocal may still be appropriate when:

* The application genuinely needs mutable state associated with the current thread.
* An existing library or framework relies on ThreadLocal semantics.
* The value needs to be updated during execution rather than established as a scoped binding.

Scoped Values are not a drop-in replacement for every ThreadLocal use case.

### 7. Advantages

1. **Bounded lifecycle:** Bindings are automatically restored when the scoped operation completes.
2. **Safer context propagation:** The API supports one-way transmission of contextual data.
3. **Cleaner method signatures:** Intermediate methods do not need to accept and forward context parameters.
4. **Nested execution support:** Rebinding allows a nested operation to temporarily override an existing value.
5. **Structured concurrency support:** Bindings can be inherited by child tasks created through `StructuredTaskScope`.
6. **Virtual thread friendly:** The API is designed to reduce the overhead associated with propagating context across large numbers of threads.

### 8. Limitations and Considerations

#### 8.1 Values Should Be Immutable

Scoped Values establish immutable bindings, but they do not make the referenced object immutable.

For example:

```
static final ScopedValue<Map<String, String>> CONTEXT =
        ScopedValue.newInstance();
```

The binding cannot be changed through the ScopedValue API, but the `Map` itself may still be mutable.

Prefer immutable values, especially when sharing context across threads. If mutable objects are shared, access must be appropriately synchronized.

#### 8.2 Bindings Are Not Globally Available

A scoped value can only be read when a binding is active for the current thread.

Calling `get()` outside the scope results in `NoSuchElementException`.

#### 8.3 Thread Inheritance Is Structured

Scoped Values do not automatically propagate to every thread created by the application.

For cross-thread inheritance, use the supported structured concurrency mechanism. Other execution models need an explicit context propagation strategy.

#### 8.4 Avoid Excessive Scoped Value Keys

Scoped Values are designed for relatively small numbers of contextual bindings.

They are best suited to cross-cutting context such as identity, tenant, and request metadata—not as a general-purpose storage mechanism for large amounts of application state.

#### 8.5 Not a Replacement for Explicit Business Parameters

Do not use Scoped Values to hide ordinary business inputs.

For example, an order amount, account number, or payment instruction should generally remain an explicit method parameter. Scoped Values are intended for contextual information that needs to be available across a call chain.

### 9. Compatibility and Migration

#### Java Version History

| Java Version | Status    | Reference |
| ------------ | --------- | --------- |
| Java 20      | Incubator | JEP 429   |
| Java 21      | Preview   | JEP 446   |
| Java 22      | Preview   | JEP 464   |
| Java 23      | Preview   | JEP 481   |
| Java 24      | Preview   | JEP 487   |
| Java 25      | Final     | JEP 506   |

Java 25 is the first release in which Scoped Values are a permanent API.

#### Migration from Java 21–24

When migrating from an earlier preview version:

* Review the API against the final Java 25 documentation.
* Replace older preview-era usage with the final `ScopedValue.where(...).run(...)` or `call(...)` style.
* Review nested binding and exception-handling behavior.
* Remove preview compiler and runtime flags when no other preview feature requires them.

#### Maven Configuration

For Java 25, configure the Maven Compiler Plugin to use release 25:

```
<properties>
    <maven.compiler.release>25</maven.compiler.release>
</properties>
```

Scoped Values are part of the standard JDK. No external Maven dependency is required.

### 10. Summary

Scoped Values provide a structured alternative to ThreadLocal for sharing contextual data across method calls.

They establish a value for a bounded execution scope, allow downstream methods to access it without additional parameters, and automatically restore the previous binding when the scope completes.

For backend applications, they are particularly useful for request context, tenant metadata, authenticated identity, and context propagation into structured concurrent tasks.

**Key takeaway:** Use Scoped Values for immutable contextual data that needs to flow down a call chain. Keep business inputs explicit, and use ThreadLocal when mutable thread-associated state is genuinely required.

### 11. References

* [JEP 506 – Scoped Values](https://openjdk.org/jeps/506)
* [Java 25 API – ScopedValue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ScopedValue.html)
* [Java 25 API – ScopedValue.Carrier](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ScopedValue.Carrier.html)
* [Java 25 Migration Guide](https://docs.oracle.com/en/java/javase/25/migrate/significant-changes-jdk-25.html)
* [Java 25 – Structured Concurrency](https://docs.oracle.com/en/java/javase/25/core/structured-concurrency.html)
