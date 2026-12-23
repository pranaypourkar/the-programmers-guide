# \[Preview] Structured Concurrency

**JEP:** 505\
**Status:** Preview (Fifth Preview)\
**Introduced:** Java 19 (Incubator)\
**Preview history:** Java 21–25\
**Package:** `java.util.concurrent`

### 1. Overview

Structured Concurrency introduces an API for managing multiple related concurrent tasks as a single unit of work.

In traditional concurrency, developers often submit independent tasks to executors, wait for their results, and handle failures and cancellation separately. This can make it difficult to understand the relationship between the parent operation and its child tasks.

Structured Concurrency introduces a structured model:

* A parent task creates a scope.
* The parent forks concurrent subtasks within that scope.
* The parent joins the scope and waits for the required outcome.
* Failures can trigger cancellation of unfinished subtasks.
* The scope closes only after its child tasks have terminated.

This creates a clear relationship between the lifetime of a parent operation and the concurrent work it starts.

The API is particularly useful for backend services that need to fetch data from multiple independent services before constructing a response.

### 2. Problem Statement

Consider a backend API that needs to return a customer dashboard containing:

* Customer profile
* Account information
* Recent transactions
* Loan information

These operations can execute independently. Running them sequentially increases response time unnecessarily.

A traditional approach using `ExecutorService` might look like this:

```
ExecutorService executor = Executors.newFixedThreadPool(4);

Future<Customer> customerFuture =
        executor.submit(() -> customerService.getCustomer(customerId));

Future<List<Account>> accountsFuture =
        executor.submit(() -> accountService.getAccounts(customerId));

Future<List<Transaction>> transactionsFuture =
        executor.submit(() -> transactionService.getTransactions(customerId));

try {
    Customer customer = customerFuture.get();
    List<Account> accounts = accountsFuture.get();
    List<Transaction> transactions = transactionsFuture.get();

    return new DashboardResponse(customer, accounts, transactions);

} catch (Exception exception) {
    customerFuture.cancel(true);
    accountsFuture.cancel(true);
    transactionsFuture.cancel(true);
    throw new RuntimeException(exception);
}
```

This approach works, but the application must manage several concerns:

* Tracking individual futures
* Waiting for task completion
* Handling exceptions from different tasks
* Cancelling unfinished tasks when one operation fails
* Ensuring that submitted tasks do not outlive the parent request
* Managing executor lifecycle and thread allocation

As the number of concurrent operations increases, this coordination logic becomes more complicated.

Structured Concurrency addresses these concerns by treating related tasks as one unit of work.

### 3. What’s New in Java 25

Java 25 introduces the fifth preview of Structured Concurrency through JEP 505.

The API is centered around:

```
StructuredTaskScope
```

It provides a structured way to fork subtasks, coordinate their completion, handle failures, and manage cancellation.

The main operations are:

<table data-header-hidden><thead><tr><th width="293"></th><th></th></tr></thead><tbody><tr><td>API</td><td>Purpose</td></tr><tr><td><code>StructuredTaskScope.open()</code></td><td>Opens a new scope using the default policy</td></tr><tr><td><code>StructuredTaskScope.open(joiner)</code></td><td>Opens a scope with a custom completion policy</td></tr><tr><td><code>fork(Callable)</code></td><td>Starts a value-returning subtask</td></tr><tr><td><code>fork(Runnable)</code></td><td>Starts a subtask without a result</td></tr><tr><td><code>join()</code></td><td>Waits for the scope's required outcome</td></tr><tr><td><code>Subtask.get()</code></td><td>Retrieves the result of a successfully completed subtask</td></tr><tr><td><code>Subtask.state()</code></td><td>Retrieves the subtask state</td></tr><tr><td><code>Subtask.exception()</code></td><td>Retrieves the exception from a failed subtask</td></tr><tr><td><code>close()</code></td><td>Cancels unfinished subtasks and waits for their termination</td></tr></tbody></table>

By default, each forked subtask runs in a new virtual thread.

#### Important Java 25 API change

The Java 25 preview significantly changes the API compared with earlier previews.

Earlier versions used patterns such as:

```
new StructuredTaskScope.ShutdownOnFailure()
```

Java 25 replaces this approach with:

```
StructuredTaskScope.open()
```

The desired completion and cancellation policy is now selected through a `Joiner`.

Do not use examples based on the older `ShutdownOnFailure` or `ShutdownOnSuccess` classes when writing Java 25 code.

### 4. How It Works

#### 4.1 Basic Structured Concurrency

The basic workflow consists of four steps:

1. Open a structured task scope.
2. Fork independent subtasks.
3. Join the scope and process the results.
4. Close the scope.

```
import java.util.concurrent.StructuredTaskScope;
import java.util.concurrent.StructuredTaskScope.Subtask;

public class CustomerService {

    public CustomerDashboard getDashboard(String customerId)
            throws InterruptedException {

        try (var scope = StructuredTaskScope.open()) {

            Subtask<Customer> customer =
                    scope.fork(() -> fetchCustomer(customerId));

            Subtask<AccountSummary> accounts =
                    scope.fork(() -> fetchAccounts(customerId));

            Subtask<TransactionSummary> transactions =
                    scope.fork(() -> fetchTransactions(customerId));

            // Wait for all subtasks to succeed.
            scope.join();

            return new CustomerDashboard(
                    customer.get(),
                    accounts.get(),
                    transactions.get()
            );
        }
    }

    private Customer fetchCustomer(String customerId) {
        return new Customer(customerId);
    }

    private AccountSummary fetchAccounts(String customerId) {
        return new AccountSummary();
    }

    private TransactionSummary fetchTransactions(String customerId) {
        return new TransactionSummary();
    }
}
```

The three operations execute concurrently rather than sequentially.

The default `open()` policy waits for all subtasks to succeed. If any subtask fails, the scope is cancelled and `join()` throws `StructuredTaskScope.FailedException`.

The result of `join()` is `null` when all subtasks succeed. The individual results are retrieved through their respective `Subtask` objects.

#### 4.2 Understanding the Lifecycle

The following illustrates the relationship between a parent operation and its subtasks.

```
Parent Request
     |
     v
Open StructuredTaskScope
     |
     +-------------------+-------------------+
     |                   |                   |
     v                   v                   v
 Fork Customer      Fork Accounts      Fork Transactions
     |                   |                   |
     v                   v                   v
 Execute Task        Execute Task        Execute Task
     |                   |                   |
     +-------------------+-------------------+
                         |
                         v
                       join()
                         |
              +----------+----------+
              |                     |
              v                     v
        All succeed              A task fails
              |                     |
              v                     v
        Read results          Cancel unfinished
              |                subtasks
              v                     |
        Build response             v
              |                Wait for termination
              +----------+----------+
                         |
                         v
                    Close Scope
```

The parent operation does not continue beyond the scope while its child tasks are still running.

This is the key difference between structured concurrency and unstructured task submission.

#### 4.3 Forking Subtasks

Use `fork()` to start a concurrent operation.

For a task that returns a result:

```
Subtask<Customer> customer =
        scope.fork(() -> customerService.getCustomer(customerId));
```

For a task that does not return a result:

```
scope.fork(() -> auditService.recordAccess(customerId));
```

By default, a new virtual thread is created for each subtask.

This makes the API suitable for applications that perform many concurrent I/O operations.

#### 4.4 Joining Subtasks

Use `join()` to wait for the outcome defined by the scope's `Joiner`.

```
scope.join();
```

With the default policy:

* The scope waits for all subtasks to complete successfully.
* If a subtask fails, the scope is cancelled.
* The failure is propagated through `StructuredTaskScope.FailedException`.

`join()` can throw `InterruptedException` if the owner thread is interrupted while waiting.

The owner thread is the thread that opened the scope. Operations such as `fork()`, `join()`, and `close()` are restricted to the owner thread.

#### 4.5 Retrieving Subtask Results

After joining, use `Subtask.get()` to retrieve the result of a successful subtask.

```
scope.join();

Customer customer = customerTask.get();
AccountSummary accounts = accountTask.get();
```

Calling `get()` before joining is not permitted.

A failed or unavailable subtask does not have a successful result to retrieve.

The `Subtask` API also provides:

```
subtask.state();
subtask.exception();
```

These methods can be useful when implementing a completion policy that allows failed subtasks to be inspected rather than immediately propagating the failure.

### 5. Joiners and Completion Policies

A `Joiner` determines how the scope handles subtask completion and what result `join()` produces.

Java 25 provides several built-in joiners.

| Joiner                         | Behavior                                                        |
| ------------------------------ | --------------------------------------------------------------- |
| `awaitAllSuccessfulOrThrow()`  | Waits for all subtasks to succeed; cancels on failure           |
| `allSuccessfulOrThrow()`       | Returns all successful subtasks as a stream; cancels on failure |
| `anySuccessfulResultOrThrow()` | Returns the first successful result; cancels remaining work     |
| `awaitAll()`                   | Waits for all subtasks, regardless of success or failure        |

#### 5.1 Default Policy: All Subtasks Must Succeed

The no-argument factory method:

```
StructuredTaskScope.open()
```

uses the equivalent of:

```
StructuredTaskScope.open(
        StructuredTaskScope.Joiner.awaitAllSuccessfulOrThrow()
);
```

This is appropriate when all operations are required to build a valid response.

For example, a payment summary might require account details, transaction details, and payment limits. If one of these operations fails, the complete response cannot be constructed reliably.

#### 5.2 Using `allSuccessfulOrThrow()`

Use this joiner when all subtasks return the same result type and you want a stream of their results.

```
import java.util.concurrent.StructuredTaskScope;
import java.util.concurrent.StructuredTaskScope.Joiner;
import java.util.concurrent.StructuredTaskScope.Subtask;

import java.util.List;

public class CustomerService {

    public List<Customer> getCustomers(List<String> customerIds)
            throws InterruptedException {

        try (var scope = StructuredTaskScope.open(
                Joiner.<Customer>allSuccessfulOrThrow())) {

            for (String customerId : customerIds) {
                scope.fork(() -> fetchCustomer(customerId));
            }

            return scope.join()
                    .map(Subtask::get)
                    .toList();
        }
    }

    private Customer fetchCustomer(String customerId) {
        return new Customer(customerId);
    }
}
```

The result stream contains subtasks in the order in which they were forked.

If any subtask fails, the scope is cancelled and `join()` throws.

This is useful for processing a collection of independent records concurrently.

#### 5.3 Using `anySuccessfulResultOrThrow()`

Some applications need only one successful result from multiple alternative operations.

For example, a service might query multiple independent providers and accept the first successful response.

```
import java.util.concurrent.StructuredTaskScope;
import java.util.concurrent.StructuredTaskScope.Joiner;

public class ExchangeRateService {

    public ExchangeRate getRate(String currency)
            throws InterruptedException {

        try (var scope = StructuredTaskScope.open(
                Joiner.<ExchangeRate>anySuccessfulResultOrThrow())) {

            scope.fork(() -> providerA.getRate(currency));
            scope.fork(() -> providerB.getRate(currency));
            scope.fork(() -> providerC.getRate(currency));

            return scope.join();
        }
    }
}
```

When one subtask succeeds, the joiner cancels the remaining subtasks.

If every subtask fails, `join()` throws `StructuredTaskScope.FailedException`.

This pattern is useful for alternative providers, replicas, or redundant read operations.

It is not suitable when all providers must contribute to the final result.

#### 5.4 Using `awaitAll()`

Use `awaitAll()` when all subtasks must finish, but their failures should not automatically cancel the other subtasks.

```
try (var scope = StructuredTaskScope.open(
        StructuredTaskScope.Joiner.<Void>awaitAll())) {

    var first = scope.fork(() -> updateSearchIndex());
    var second = scope.fork(() -> publishNotification());

    scope.join();

    System.out.println(first.state());
    System.out.println(second.state());
}
```

The `join()` method returns `null` after all subtasks complete.

This joiner does not automatically propagate subtask failures. Inspect individual subtask states and exceptions when failure information is required.

This is useful for independent operations where one failure should not prevent the other operation from completing.

### 6. Failure Handling and Cancellation

One of the main benefits of Structured Concurrency is coordinated failure handling.

Consider a request that starts three operations:

* Fetch customer details
* Fetch account information
* Fetch transaction history

If fetching account information fails, waiting for the other operations may be unnecessary.

With the default joiner, a subtask failure triggers scope cancellation.

The scope interrupts unfinished subtasks and the parent receives a failure through `join()`.

Example:

```
public DashboardResponse getDashboard(String customerId)
        throws InterruptedException {

    try (var scope = StructuredTaskScope.open()) {

        var customer = scope.fork(
                () -> customerService.getCustomer(customerId)
        );

        var accounts = scope.fork(
                () -> accountService.getAccounts(customerId)
        );

        var transactions = scope.fork(
                () -> transactionService.getTransactions(customerId)
        );

        scope.join();

        return new DashboardResponse(
                customer.get(),
                accounts.get(),
                transactions.get()
        );
    }
}
```

#### Important cancellation considerations

Cancellation is cooperative.

When a subtask is interrupted:

* Blocking operations that support interruption can terminate.
* Code that checks the interrupt status can respond appropriately.
* Operations that ignore interruption may continue running.

For example, a task performing a long-running computation should periodically check its interruption status:

```
private Result calculate() throws InterruptedException {

    while (hasMoreWork()) {

        if (Thread.currentThread().isInterrupted()) {
            throw new InterruptedException(
                    "Calculation was cancelled"
            );
        }

        processNextBatch();
    }

    return new Result();
}
```

Do not assume that cancellation forcibly terminates a thread.

### 7. Structured Concurrency with Scoped Values

Scoped Values and Structured Concurrency complement each other.

Scoped Values provide contextual data to methods and supported child threads. Structured Concurrency manages the lifecycle of related concurrent tasks.

For example, a request ID can be established once and accessed by child tasks.

```
import java.lang.ScopedValue;
import java.util.concurrent.StructuredTaskScope;

public class RequestService {

    private static final ScopedValue<String> REQUEST_ID =
            ScopedValue.newInstance();

    public void processRequest(String requestId)
            throws InterruptedException {

        ScopedValue.where(REQUEST_ID, requestId).run(() -> {

            try (var scope = StructuredTaskScope.open()) {

                scope.fork(() -> loadAccounts());
                scope.fork(() -> loadTransactions());

                scope.join();
            }
        });
    }

    private AccountSummary loadAccounts() {
        String requestId = REQUEST_ID.get();

        return accountService.load(requestId);
    }

    private TransactionSummary loadTransactions() {
        String requestId = REQUEST_ID.get();

        return transactionService.load(requestId);
    }
}
```

The structured task scope is created inside the scoped-value binding. Its child tasks inherit the binding.

This is useful for request IDs, tenant information, and other contextual metadata.

### 8. Practical Backend Use Cases

#### 8.1 Aggregating Data from Multiple Services

A backend-for-frontend or aggregation service can fetch independent data concurrently.

Example:

```
Dashboard API
    |
    +-- Customer Service
    |
    +-- Account Service
    |
    +-- Transaction Service
    |
    +-- Loan Service
```

The parent operation joins the tasks and builds a response once the required operations complete.

#### 8.2 Parallel Database Reads

Independent database reads can execute concurrently when the application and database connection pool can support the additional parallelism.

Examples include:

* Account summary
* Transaction history
* Beneficiary list
* Payment limits

Use separate transaction and connection handling where required. Structured Concurrency does not make a set of independent database operations one atomic transaction.

#### 8.3 Redundant Service Providers

When an operation can be served by multiple independent providers, the application can return the first successful result.

Examples include:

* Exchange-rate providers
* Read replicas
* External reference-data providers
* Redundant read-only APIs

Use `anySuccessfulResultOrThrow()` when the first successful result is sufficient.

#### 8.4 Batch Processing

A collection of independent records can be processed concurrently using `fork()` and `allSuccessfulOrThrow()`.

For large input collections, avoid creating an unbounded number of subtasks. Apply suitable batching or concurrency limits.

#### 8.5 Coordinated Background Operations

A request may trigger multiple related operations that must finish before the request can complete.

Examples include:

* Updating related search indexes
* Loading dependent configuration
* Preparing multiple sections of a response
* Running independent validation checks

Structured scopes help keep the work associated with the initiating operation.

### 9. Structured Concurrency vs Other Concurrency APIs

| Aspect            | StructuredTaskScope                             | ExecutorService                            | CompletableFuture                                  |
| ----------------- | ----------------------------------------------- | ------------------------------------------ | -------------------------------------------------- |
| Main purpose      | Coordinate related concurrent tasks as one unit | Manage and execute submitted tasks         | Compose asynchronous computations                  |
| Task relationship | Explicit parent-child scope                     | Usually independent submissions            | Defined through completion stages                  |
| Default execution | Virtual threads                                 | Depends on executor                        | Depends on the async execution method and executor |
| Failure handling  | Joiner-based policy                             | Future-based exception handling            | Completion-stage exception handling                |
| Cancellation      | Coordinated scope cancellation                  | Individual future or executor cancellation | Completion-stage cancellation semantics            |
| Lifecycle         | Bounded by scope                                | Managed by executor and futures            | Managed through completion stages                  |
| Best suited for   | Related concurrent subtasks                     | General task execution and scheduling      | Asynchronous pipelines and composition             |

Structured Concurrency does not make these APIs obsolete.

Choose the API based on the execution model:

* Use `StructuredTaskScope` when concurrent operations belong to one parent operation and should complete within its lifetime.
* Use `ExecutorService` for general task submission, scheduling, and executor-managed workloads.
* Use `CompletableFuture` for asynchronous composition and APIs that expose completion stages.

### 10. Advantages

1. **Clear task ownership:** Every subtask belongs to a parent scope.
2. **Coordinated cancellation:** A failure can trigger cancellation of unfinished related tasks.
3. **Simpler error handling:** Joiners define how task completion and failures are handled.
4. **Predictable lifecycle:** A scope does not finish closing until its child threads have terminated.
5. **Virtual thread integration:** Subtasks run on virtual threads by default.
6. **Better observability:** The parent-child relationship makes concurrent operations easier to understand in thread dumps and diagnostic tooling.
7. **Scoped Values integration:** Contextual data can be inherited by supported child tasks.

### 11. Limitations and Considerations

#### 11.1 Preview Feature

Structured Concurrency is still a preview feature in Java 25.

Its API is not permanent and may change in future Java releases.

Avoid exposing preview API types across widely shared library boundaries unless the project is prepared to manage preview compatibility.

#### 11.2 Cancellation Is Cooperative

Structured Concurrency relies on interruption to cancel unfinished tasks.

Tasks must respond appropriately to interruption. Code that ignores interruption can delay scope closure.

#### 11.3 Not Every Operation Should Be Concurrent

Concurrency is useful when operations are independent.

Do not run dependent operations concurrently if one operation requires the result of another.

For example:

```
Create Payment
      |
      v
Validate Payment
      |
      v
Submit Payment
      |
      v
Record Result
```

These steps have dependencies and should not be executed as independent parallel tasks.

#### 11.4 Resource Constraints Still Apply

Virtual threads make it easier to create large numbers of concurrent tasks, but they do not remove resource constraints.

Consider:

* Database connection pool capacity
* HTTP connection limits
* External service rate limits
* Memory usage
* Downstream service capacity

Use appropriate concurrency limits and batching for high-volume workloads.

#### 11.5 Scope Closure Can Wait

The scope waits for its child threads to terminate during closure.

A task that does not respond to interruption can delay the parent operation, even after cancellation has been requested.

#### 11.6 Not a Replacement for Reactive Programming

Structured Concurrency is useful for synchronous-style concurrent operations.

Reactive programming remains relevant for event-driven processing, streaming, backpressure, and non-blocking pipelines.

Choose based on the application requirements rather than replacing an existing reactive architecture solely because Structured Concurrency is available.

### 12. Compatibility and Migration

#### Java Version History

| Java Version | Status           | Reference |
| ------------ | ---------------- | --------- |
| Java 19      | Incubator        | JEP 428   |
| Java 20      | Second Incubator | JEP 437   |
| Java 21      | Preview          | JEP 453   |
| Java 22      | Second Preview   | JEP 462   |
| Java 23      | Third Preview    | JEP 480   |
| Java 24      | Fourth Preview   | JEP 499   |
| Java 25      | Fifth Preview    | JEP 505   |

#### Java 25 Preview Configuration

Since Structured Concurrency is a preview feature, enable preview features during both compilation and execution.

**Maven Compiler Plugin:**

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

**Run the application:**

```
java --enable-preview -jar application.jar
```

For direct compilation and execution:

```
javac --release 25 --enable-preview StructuredConcurrencyExample.java

java --enable-preview StructuredConcurrencyExample
```

The runtime must also enable preview features. If tests use Structured Concurrency, configure the test JVM with `--enable-preview` as well.

#### Migration from Java 21–24 Previews

When migrating earlier preview implementations:

* Replace constructors such as `new StructuredTaskScope.ShutdownOnFailure()` with the appropriate `StructuredTaskScope.open(...)` factory.
* Replace policy-specific scope subclasses with `Joiner` implementations.
* Use `join()` to obtain the configured outcome.
* Review exception handling because the Java 25 API propagates failures through `StructuredTaskScope.FailedException`.
* Review configuration and timeout handling against the Java 25 API.
* Recompile and test with the Java 25 preview flags.

Do not assume earlier preview examples are source-compatible with Java 25.

### 13. Summary

Structured Concurrency provides a structured approach to managing related concurrent tasks.

Instead of treating each task as an independent execution unit, it groups tasks under a parent scope and coordinates their completion, failure handling, and cancellation.

For backend services, it is especially useful when an API needs to aggregate data from multiple independent services or execute related operations concurrently.

**Key takeaway:** Use Structured Concurrency when concurrent tasks belong to the same logical operation and should share a clearly defined lifecycle. In Java 25, remember that the API is still a preview feature and requires preview flags.

### 14. References

* [JEP 505 – Structured Concurrency (Fifth Preview)](https://openjdk.org/jeps/505)
* [Java 25 API – StructuredTaskScope](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/StructuredTaskScope.html)
* [Java 25 API – StructuredTaskScope.Joiner](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/StructuredTaskScope.Joiner.html)
* [Java 25 API – StructuredTaskScope.Subtask](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/StructuredTaskScope.Subtask.html)
* [Oracle Java 25 – Structured Concurrency Guide](https://docs.oracle.com/en/java/javase/25/core/structured-concurrency.html)
* [JEP 506 – Scoped Values](https://openjdk.org/jeps/506)
