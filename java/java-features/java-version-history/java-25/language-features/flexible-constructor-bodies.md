# Flexible Constructor Bodies

> **JEP:** 513\
> **Introduced:** Java 22 (Preview)\
> **Finalized:** Java 25\
> **Status in Java 25:** Final\
> **Category:** Language Features\
> **Previous JEPs:** JEP 447, JEP 482, JEP 492

### 1. Overview

Flexible Constructor Bodies allow developers to execute selected statements before invoking another constructor through `super(...)` or `this(...)`.

Before Java 25, Java required an explicit constructor invocation to be the first statement in a constructor body. This restriction made it difficult to perform validation, initialization-related calculations, or other preparation before calling the superclass constructor.

Java 25 removes this restriction while maintaining object initialization safety.

Developers can now perform operations such as:

* Validate constructor arguments.
* Perform calculations before invoking the superclass constructor.
* Normalize input values.
* Throw exceptions before superclass construction.
* Prepare values that will be passed to `super(...)` or `this(...)`.

The important restriction is that statements executed before the constructor invocation must not improperly access the object currently being constructed.

### 2. Problem Statement

Consider a class hierarchy where a subclass extends a superclass and needs to validate constructor arguments before invoking the superclass constructor.

#### Before Java 25

```
class Account {

    private final String accountHolder;

    Account(String accountHolder) {
        this.accountHolder = accountHolder;
    }
}

class SavingsAccount extends Account {

    SavingsAccount(String accountHolder) {
        super(accountHolder);

        if (accountHolder == null || accountHolder.isBlank()) {
            throw new IllegalArgumentException(
                "Account holder cannot be empty"
            );
        }
    }
}
```

There are two problems with this approach:

1. The superclass constructor executes before the subclass validation.
2. Invalid arguments are detected only after the superclass constructor has executed.

If the superclass constructor performs expensive initialization or other side effects, those operations may happen unnecessarily.

#### Previous Workaround

Before Java 25, developers could move validation into a static helper method and invoke it as part of the `super(...)` arguments.

```
class SavingsAccount extends Account {

    SavingsAccount(String accountHolder) {
        super(validateAccountHolder(accountHolder));
    }

    private static String validateAccountHolder(String accountHolder) {
        if (accountHolder == null || accountHolder.isBlank()) {
            throw new IllegalArgumentException(
                "Account holder cannot be empty"
            );
        }

        return accountHolder;
    }
}
```

Although this works, more complex initialization logic can become difficult to express inside constructor arguments.

Java 25 provides a more natural way to perform this work directly inside the constructor.

### 3. What's New in Java 25

Java 25 allows selected statements to appear before an explicit constructor invocation.

This introduces two logical sections within a constructor body:

* **Prologue:** Statements executed before `super(...)` or `this(...)`.
* **Epilogue:** Statements executed after the constructor invocation.

#### 3.1 Statements Before super()

Consider the earlier `SavingsAccount` example.

**Java 25:**

```
class Account {

    private final String accountHolder;

    Account(String accountHolder) {
        this.accountHolder = accountHolder;
    }
}

class SavingsAccount extends Account {

    SavingsAccount(String accountHolder) {

        if (accountHolder == null || accountHolder.isBlank()) {
            throw new IllegalArgumentException(
                "Account holder cannot be empty"
            );
        }

        super(accountHolder);
    }
}
```

Now validation happens before the superclass constructor is invoked.

The constructor can reject invalid input without executing the superclass initialization logic.

#### 3.2 Perform Calculations Before super()

Developers can perform calculations and prepare values before invoking the superclass constructor.

```
class Amount {

    private final String value;

    Amount(String value) {
        this.value = value;
    }
}

class PositiveAmount extends Amount {

    PositiveAmount(long value) {

        if (value <= 0) {
            throw new IllegalArgumentException(
                "Amount must be positive"
            );
        }

        String normalizedValue = Long.toString(value);

        super(normalizedValue);
    }
}
```

In this example:

1. The constructor validates the supplied amount.
2. It converts the amount into a string.
3. It passes the calculated value to the superclass constructor.

This is particularly useful when superclass constructors require values that need validation or transformation.

#### 3.3 Statements Before this()

Flexible constructor bodies also allow statements before an explicit constructor invocation using `this(...)`.

Consider a class that provides multiple constructors.

```
class PaymentRequest {

    private final String reference;
    private final long amount;

    PaymentRequest(String reference, long amount) {

        if (reference == null || reference.isBlank()) {
            throw new IllegalArgumentException(
                "Reference cannot be empty"
            );
        }

        if (amount <= 0) {
            throw new IllegalArgumentException(
                "Amount must be positive"
            );
        }

        this(reference.trim(), amount, true);
    }

    private PaymentRequest(
            String reference,
            long amount,
            boolean validated
    ) {
        this.reference = reference;
        this.amount = amount;
    }
}
```

The first constructor validates its parameters before delegating to another constructor in the same class.

This allows validation to happen before constructor chaining.

#### 3.4 Constructor Prologue and Epilogue

Java 25 introduces two useful conceptual sections.

```
class Customer extends Person {

    private final String customerType;

    Customer(String name, String customerType) {

        // PROLOGUE
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException(
                "Name cannot be empty"
            );
        }

        String normalizedName = name.trim();

        // Constructor invocation
        super(normalizedName);

        // EPILOGUE
        this.customerType = customerType;
    }
}
```

The execution order is:

| Stage | Operation                     |
| ----- | ----------------------------- |
| 1     | Execute prologue statements   |
| 2     | Invoke superclass constructor |
| 3     | Execute epilogue statements   |
| 4     | Complete object construction  |

The prologue is optional, and the epilogue can also be empty.

### 4. How It Works

Flexible Constructor Bodies introduce the concept of an **Early Construction Context**.

The early construction context includes:

* Statements appearing before an explicit constructor invocation.
* Expressions used in the arguments to `super(...)` or `this(...)`.

The Java compiler applies restrictions to ensure that the object is not accessed before its superclass construction has completed.

#### 4.1 What Is Allowed?

The following operations are useful in the early construction context:

| Operation                                    | Allowed |
| -------------------------------------------- | ------- |
| Validate constructor parameters              | Yes     |
| Perform calculations                         | Yes     |
| Declare local variables                      | Yes     |
| Invoke static methods                        | Yes     |
| Throw exceptions                             | Yes     |
| Reference constructor parameters             | Yes     |
| Prepare arguments for `super(...)`           | Yes     |
| Access the current object's instance methods | No      |
| Read the current object's instance fields    | No      |
| Use `this` to access the current object      | No      |

There are specific language rules for assigning certain instance fields that have not yet been initialized. These are not equivalent to unrestricted access to instance fields.

#### 4.2 Why Is Access to this Restricted?

Consider:

```
class Parent {

    Parent() {
        initialize();
    }

    void initialize() {
        System.out.println("Parent initialization");
    }
}

class Child extends Parent {

    private String name = "Default";

    Child(String name) {

        // Invalid: cannot access this.name here
        // this.name = name;

        super();

        this.name = name;
    }

    @Override
    void initialize() {
        System.out.println(name);
    }
}
```

Java permits superclass constructors to invoke overridden methods. Such calls can reach subclass implementations before the subclass's normal initialization has completed.

The restrictions on early construction context help prevent unsafe access to the object while its superclass constructor has not yet completed.

**Important:** Flexible Constructor Bodies do not eliminate the general risks of calling overridable methods from constructors. That remains an object-oriented design consideration.

### 5. Real-World Use Cases

#### 5.1 Backend Request Validation

Consider a backend service model that extends a common request class.

```
class BaseRequest {

    private final String requestId;

    BaseRequest(String requestId) {
        this.requestId = requestId;
    }
}

class PaymentRequest extends BaseRequest {

    private final BigDecimal amount;

    PaymentRequest(String requestId, BigDecimal amount) {

        if (requestId == null || requestId.isBlank()) {
            throw new IllegalArgumentException(
                "Request ID is required"
            );
        }

        if (amount == null || amount.signum() <= 0) {
            throw new IllegalArgumentException(
                "Amount must be positive"
            );
        }

        super(requestId.trim());

        this.amount = amount;
    }
}
```

This allows the subclass to validate incoming values before delegating construction to the base request.

#### 5.2 Normalizing Input Data

Constructor arguments may need normalization before being passed to a superclass.

```
class User {

    private final String username;

    User(String username) {
        this.username = username;
    }
}

class AdminUser extends User {

    AdminUser(String username) {

        if (username == null || username.isBlank()) {
            throw new IllegalArgumentException(
                "Username is required"
            );
        }

        String normalizedUsername =
            username.trim().toLowerCase(Locale.ROOT);

        super(normalizedUsername);
    }
}
```

This avoids moving simple normalization logic into separate helper methods solely because of constructor invocation ordering.

#### 5.3 Domain Model Construction

Domain models often require strict validation of input parameters.

Flexible constructor bodies allow validation before invoking base-class construction logic.

This can be useful in:

* Financial transaction models.
* Payment domain objects.
* Account and customer hierarchies.
* Request and response models.
* Custom exception hierarchies.

#### 5.4 Constructor Chaining

When multiple constructors delegate to a common constructor using `this(...)`, validation can be performed before delegation.

This helps centralize object creation while keeping the individual constructors expressive.

### 6. Advantages

<table data-header-hidden><thead><tr><th width="231.5"></th><th></th></tr></thead><tbody><tr><td>Advantage</td><td>Description</td></tr><tr><td>Early validation</td><td>Validate constructor arguments before superclass construction.</td></tr><tr><td>Better readability</td><td>Avoid complex static helper calls inside <code>super(...)</code>.</td></tr><tr><td>Flexible initialization</td><td>Perform calculations and prepare constructor arguments.</td></tr><tr><td>Better exception handling</td><td>Reject invalid input earlier in the construction process.</td></tr><tr><td>Improved constructor chaining</td><td>Perform validation before calling <code>this(...)</code>.</td></tr><tr><td>Reduced boilerplate</td><td>Simplifies some constructor-related workarounds.</td></tr></tbody></table>

### 7. Limitations and Considerations

1. **No unrestricted object access:** The current object cannot be accessed freely before constructor invocation.
2. **Initialization safety:** Java continues to enforce restrictions on accessing instance fields and methods in the early construction context.
3. **Constructor invocation rules remain:** A constructor cannot directly or indirectly invoke itself through constructor chaining.
4. **Not a replacement for factory methods:** Complex object creation workflows may still be better handled through factories or builders.
5. **Superclass side effects:** Early validation can prevent unnecessary superclass construction, but it does not make superclass constructors with side effects inherently safe.
6. **Existing design considerations remain:** Calling overridable methods from constructors can still produce unexpected behaviour.

### 8. Compatibility and Migration

| Java Version | JEP     | Status         |
| ------------ | ------- | -------------- |
| Java 21      | —       | Not available  |
| Java 22      | JEP 447 | First Preview  |
| Java 23      | JEP 482 | Second Preview |
| Java 24      | JEP 492 | Third Preview  |
| Java 25      | JEP 513 | Final          |

#### Compiler Configuration

In Java 22, 23 and 24, the feature required Preview configuration.

For Java 25, no Preview flag is required.

**Java 25 compilation:**

```
javac --release 25 Example.java
```

**Maven configuration:**

```
<properties>
    <maven.compiler.release>25</maven.compiler.release>
</properties>
```

#### Migration Recommendation

When upgrading from Java 21 to Java 25:

* Review subclasses that perform validation after `super(...)`.
* Identify constructors using static helper methods solely to prepare superclass arguments.
* Consider moving appropriate validation and calculations into the constructor prologue.
* Review constructor chaining using `this(...)`.
* Preserve the restrictions around accessing the object before superclass construction.

Do not introduce unnecessary constructor logic simply because the language now permits it.

### 9. Summary

Flexible Constructor Bodies remove a long-standing restriction in Java constructors by allowing selected statements before `super(...)` or `this(...)`.

The feature is particularly useful for argument validation, normalization, calculations and constructor chaining.

For backend developers, it can make domain model construction and inheritance-based designs cleaner, especially when subclasses need to validate input before invoking superclass initialization.

Java 25 finalizes this feature after three preview releases.

### 10. References

* [JEP 513 – Flexible Constructor Bodies](https://openjdk.org/jeps/513)
* [JEP 492 – Flexible Constructor Bodies (Third Preview)](https://openjdk.org/jeps/492)
* [JEP 482 – Flexible Constructor Bodies (Second Preview)](https://openjdk.org/jeps/482)
* [JEP 447 – Statements before super() (Preview)](https://openjdk.org/jeps/447)
* [Oracle – Java 25 Language Updates](https://docs.oracle.com/en/java/javase/25/language/java-se-language-updates.pdf)
* [Java Language Specification – Java SE 25](https://docs.oracle.com/javase/specs/jls/se25/html/index.html)

***

_Flexible Constructor Bodies improve constructor flexibility without weakening Java's object initialization safety rules._
