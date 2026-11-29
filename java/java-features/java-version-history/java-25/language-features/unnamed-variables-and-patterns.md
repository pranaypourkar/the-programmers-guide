# Unnamed Variables and Patterns

> **JEP:** 456\
> **Introduced:** Java 22\
> **Status in Java 25:** Final\
> **Category:** Language Features\
> **Related JEP:** JEP 443 – Unnamed Patterns and Variables (Preview)

### 1. Overview

Unnamed Variables and Patterns introduce the underscore character (`_`) as a way to declare variables and patterns whose values are intentionally unused.

In earlier Java versions, developers often declared variables only because a language construct required them, even when those variables were never referenced in the implementation.

This resulted in unnecessary variable names, compiler warnings, and additional noise in the code.

Java 22 finalized this capability, allowing developers to use `_` instead of assigning a meaningful name to a variable or pattern that is not needed.

The feature applies to:

* Local variables.
* Exception parameters.
* Lambda parameters.
* Type patterns.
* Record patterns.
* Variables declared in `for` loops and try-with-resources statements.

The primary objective is to make code more expressive by explicitly communicating that a particular value is intentionally ignored.

### 2. Problem Statement

Consider a situation where an application processes a collection of orders, but only needs to execute an operation a fixed number of times.

#### Before Java 22

```
for (Order order : orders) {
    processNextBatch();
}
```

The variable `order` is declared because the enhanced `for` loop requires an iteration variable. However, its value is never used.

The variable name suggests that the current order is relevant to the operation, even though it is not.

Similar situations occur in exception handling:

```
try {
    paymentService.processPayment(payment);
} catch (PaymentProcessingException exception) {
    log.error("Payment processing failed");
}
```

The exception variable is required by the catch declaration but is never used.

These declarations introduce unnecessary names into the code.

#### Limitations

* Unused variables make code less expressive.
* Variable names can incorrectly suggest that a value is relevant.
* Developers may receive unused-variable warnings from IDEs and static analysis tools.
* Pattern matching can become unnecessarily verbose when some components are not required.

### 3. What's New in Java 25

Java allows the underscore character (`_`) to represent an unnamed variable or pattern.

Instead of assigning a meaningful name to an unused value, developers can explicitly indicate that the value is intentionally ignored.

#### 3.1 Unnamed Local Variables

Unnamed variables can be used when a local variable must be declared but its value is not required.

**Before Java 22:**

```
for (Order order : orders) {
    processNextBatch();
}
```

**Java 22 onwards:**

```
for (Order _ : orders) {
    processNextBatch();
}
```

The underscore communicates that the iteration variable is intentionally unused.

Another example is a local variable declaration:

```
int _ = calculateChecksum();
```

This is useful when the operation itself is required, but its returned value is not needed.

#### 3.2 Unnamed Exception Parameters

Exception parameters can be unnamed when the implementation only needs to handle the exception without accessing its details.

**Before Java 22:**

```
try {
    paymentService.processPayment(payment);
} catch (PaymentProcessingException exception) {
    log.error("Payment processing failed");
}
```

**Java 22 onwards:**

```
try {
    paymentService.processPayment(payment);
} catch (PaymentProcessingException _) {
    log.error("Payment processing failed");
}
```

This makes the intention explicit: the exception is caught, but its object is not required.

#### 3.3 Unnamed Lambda Parameters

Lambda expressions sometimes require parameters that are not used in the implementation.

**Before Java 22:**

```
BiFunction<String, Integer, String> formatter =
        (unusedKey, value) -> String.valueOf(value);
```

**Java 22 onwards:**

```
BiFunction<String, Integer, String> formatter =
        (_, value) -> String.valueOf(value);
```

The first parameter is intentionally ignored, while the second parameter is used.

This is particularly useful in callbacks, event handlers, and functional programming.

#### 3.4 Unnamed Type Patterns

Unnamed patterns can be used with pattern matching when the type needs to be checked, but the matched value is not required.

**Before Java 22:**

```
if (response instanceof String responseText) {
    log.info("Response is a String");
}
```

The variable `responseText` is never used.

**Java 22 onwards:**

```
if (response instanceof String _) {
    log.info("Response is a String");
}
```

The code checks the type without introducing an unnecessary variable.

#### 3.5 Unnamed Record Patterns

Record patterns allow developers to deconstruct records and access individual components.

However, there are situations where only some components are relevant.

Consider the following record:

```
record Payment(
        String reference,
        BigDecimal amount,
        String currency
) {}
```

Suppose the application only needs to verify the amount.

**Before Java 22:**

```
if (payment instanceof Payment(
        String reference,
        BigDecimal amount,
        String currency
)) {
    processAmount(amount);
}
```

The `reference` and `currency` variables are not required.

**Java 22 onwards:**

```
if (payment instanceof Payment(
        _,
        BigDecimal amount,
        _
)) {
    processAmount(amount);
}
```

Only the required component is bound to a variable.

This is especially useful when working with records containing multiple components.

#### 3.6 Multiple Unnamed Variables and Patterns

Java allows multiple unnamed variables and patterns within the same declaration context.

For example:

```
for (int _ = 0; _ < 10; _++) {
    processNextBatch();
}
```

This example is **invalid** because an unnamed variable cannot be referenced or modified by name. The underscore is not a conventional variable identifier.

A valid example is:

```
for (Order _ : orders) {
    processNextBatch();
}
```

Similarly, multiple unnamed lambda parameters are allowed:

```
BiFunction<String, Integer, Boolean> validator =
        (_, _) -> true;
```

Both parameters are intentionally ignored.

### 4. How It Works

The underscore is treated as an unnamed declaration rather than a conventional variable identifier.

The compiler understands that the declared value exists but cannot be referenced by name.

Important characteristics:

* The variable or pattern still participates in the normal language operation.
* The value is still evaluated or matched as required.
* The unnamed declaration cannot be referenced in the code.
* Multiple unnamed declarations can coexist.
* The feature does not change the runtime semantics of the underlying operation.

For example:

```
int _ = calculateValue();
```

The method `calculateValue()` is still executed. Only the resulting value is not made available through a variable name.

### 5. Practical Use Cases

#### 5.1 Backend Event Processing

Consider an event listener where the event payload is not required, but the listener must still execute for every event.

```
events.forEach(_ -> metricsService.incrementEventCount());
```

This communicates that the callback does not depend on the event value.

#### 5.2 Exception Handling

When a particular exception is caught only to trigger fallback behaviour:

```
try {
    externalService.fetchData();
} catch (ExternalServiceException _) {
    fallbackService.execute();
}
```

Use this only when exception details are genuinely unnecessary for logging, troubleshooting or recovery.

#### 5.3 Record-Based API Responses

When processing API response records, only a subset of fields may be required.

```
record AccountResponse(
        String accountId,
        String accountName,
        BigDecimal availableBalance,
        String currency
) {}

static void processResponse(Object response) {
    if (response instanceof AccountResponse(
            _,
            _,
            BigDecimal balance,
            _
    )) {
        System.out.println(balance);
    }
}
```

The implementation explicitly identifies the only component it needs.

#### 5.4 Collection Processing

When processing a collection where only the number of elements or an iteration side effect matters:

```
for (Transaction _ : transactions) {
    transactionProcessor.processNext();
}
```

This avoids introducing an unused variable name.

### 6. Advantages

<table data-header-hidden><thead><tr><th width="243"></th><th></th></tr></thead><tbody><tr><td>Advantage</td><td>Description</td></tr><tr><td>Improved readability</td><td>Clearly communicates intentionally unused values.</td></tr><tr><td>Reduced noise</td><td>Eliminates unnecessary variable names.</td></tr><tr><td>Better pattern matching</td><td>Allows selective extraction of record components.</td></tr><tr><td>Cleaner lambdas</td><td>Avoids placeholder names such as <code>unused</code> or <code>ignored</code>.</td></tr><tr><td>Better maintainability</td><td>Makes developer intent explicit.</td></tr><tr><td>Static analysis</td><td>Helps distinguish intentional non-use from accidentally unused declarations.</td></tr></tbody></table>

### 7. Limitations and Considerations

1. **Cannot reference unnamed variables:** The underscore cannot be used to access the declared value.
2. **Not a replacement for meaningful variables:** If a value is needed later, use a properly named variable.
3. **Evaluation still happens:** Unnamed variables do not prevent method execution or suppress side effects.
4. **Debugging considerations:** Developers cannot inspect an unnamed variable through its source-level name.
5. **Logging considerations:** Avoid ignoring exception objects when their details are important for troubleshooting.
6. **Static analysis:** Tool-specific unused-variable warnings may behave differently. Verify the configuration of Checkstyle, SonarQube and IDE inspections.

### 8. Compatibility and Migration

<table data-header-hidden><thead><tr><th width="144.5"></th><th width="145"></th><th></th></tr></thead><tbody><tr><td>Java Version</td><td>Status</td><td>Description</td></tr><tr><td>Java 21</td><td>Preview</td><td>Introduced through JEP 443.</td></tr><tr><td>Java 22</td><td>Final</td><td>Finalized through JEP 456.</td></tr><tr><td>Java 23</td><td>Final</td><td>Available without Preview configuration.</td></tr><tr><td>Java 24</td><td>Final</td><td>Available without Preview configuration.</td></tr><tr><td>Java 25</td><td>Final</td><td>Standard language feature.</td></tr></tbody></table>

#### Compiler Configuration

For Java 21, the feature required Preview configuration:

```
javac --enable-preview --release 21 Example.java
```

For Java 22 and later, including Java 25, no Preview flag is required:

```
javac --release 25 Example.java
```

For Maven projects, configure the compiler release to 25:

```
<properties>
    <maven.compiler.release>25</maven.compiler.release>
</properties>
```

No additional dependencies or runtime modules are required.

#### Migration Recommendation

When upgrading from Java 21 to Java 25:

* Replace placeholder variable names with `_` where the value is genuinely unused.
* Review record patterns for unnecessary component variables.
* Review exception handlers and lambda expressions for opportunities to improve readability.
* Do not mechanically replace meaningful variable names.
* Verify compatibility with the project's Java version and static analysis rules.

### 9. Summary

Unnamed Variables and Patterns improve Java code readability by allowing developers to explicitly identify values that are intentionally unused.

The feature is particularly useful in:

* Pattern matching and record deconstruction.
* Exception handling.
* Lambda expressions.
* Collection processing.
* Local variable declarations.

Although this is a relatively small language enhancement, it helps make code more expressive and reduces unnecessary declarations.

For backend developers, the biggest practical benefits are cleaner event-handling code, simpler record pattern matching, and less clutter in callback implementations.

### 10. References

* [JEP 456 – Unnamed Variables & Patterns](https://openjdk.org/jeps/456)
* [JEP 443 – Unnamed Patterns and Variables (Preview)](https://openjdk.org/jeps/443)
* [Java Language Specification – Java SE 25](https://docs.oracle.com/javase/specs/jls/se25/html/index.html)
* [Java 25 Documentation](https://docs.oracle.com/en/java/javase/25/)
