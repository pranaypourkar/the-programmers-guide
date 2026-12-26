# Implementing Exception Handling in Java Applications

### 1. Overview

Exception handling allows Java applications to respond to abnormal conditions without abruptly terminating normal program execution.

For the Java SE 25 Developer certification, understand:

* The `Throwable` class hierarchy.
* Checked and unchecked exceptions.
* The difference between `throw` and `throws`.
* Exception propagation and stack traces.
* `try`, `catch`, and `finally` execution rules.
* Multi-catch and exception ordering.
* Try-with-resources and suppressed exceptions.
* Custom checked and unchecked exceptions.
* Exception chaining and common exception types.

Exception handling is also closely connected to constructors, method overriding, inheritance, resource management, and lambda expressions.

***

### 2. The Java Exception Hierarchy

All exceptions and errors originate from `java.lang.Throwable`.

The hierarchy is:

```
Object
  └── Throwable
        ├── Error
        │     ├── OutOfMemoryError
        │     ├── StackOverflowError
        │     └── NoClassDefFoundError
        │
        └── Exception
              ├── IOException
              ├── SQLException
              ├── ReflectiveOperationException
              │
              └── RuntimeException
                    ├── NullPointerException
                    ├── ArithmeticException
                    ├── ClassCastException
                    ├── IllegalArgumentException
                    ├── IllegalStateException
                    └── NumberFormatException
```

#### 2.1 Throwable

`Throwable` is the root class for objects that can be thrown and caught.

Important methods include:

| Method                  | Description                                              |
| ----------------------- | -------------------------------------------------------- |
| `getMessage()`          | Returns the detail message.                              |
| `getLocalizedMessage()` | Returns a localized detail message, where supported.     |
| `getCause()`            | Returns the underlying cause, if available.              |
| `initCause(Throwable)`  | Sets the cause when it has not already been initialized. |
| `printStackTrace()`     | Prints exception details and stack trace.                |
| `getStackTrace()`       | Returns the stack trace elements.                        |
| `getSuppressed()`       | Returns exceptions suppressed by this throwable.         |

#### 2.2 Error

`Error` represents serious problems generally associated with the JVM or runtime environment.

Examples:

* `OutOfMemoryError`
* `StackOverflowError`
* `NoClassDefFoundError`
* `ExceptionInInitializerError`

Applications generally should not attempt to recover from these errors through ordinary exception-handling logic.

#### 2.3 Exception

`Exception` represents conditions that an application may reasonably handle.

It has two important categories:

1. Checked exceptions.
2. Unchecked exceptions.

#### 2.4 Checked exceptions

Checked exceptions are exceptions that the compiler requires you to handle or declare.

Examples:

* `IOException`
* `SQLException`
* `ClassNotFoundException`
* `InterruptedException`
* `ParseException`

Example:

```
import java.io.FileReader;
import java.io.IOException;

public class CheckedExceptionExample {

    public static void main(String[] args) {
        try {
            FileReader reader = new FileReader("data.txt");
            reader.close();
        } catch (IOException e) {
            System.out.println("Unable to access file");
        }
    }
}
```

The compiler requires the `IOException` to be handled or declared because the file operations can throw a checked exception.

Alternatively:

```
import java.io.FileReader;
import java.io.IOException;

public class CheckedExceptionExample {

    public static void readFile() throws IOException {
        FileReader reader = new FileReader("data.txt");
        reader.close();
    }
}
```

The method declares the exception using `throws`, transferring responsibility to its caller.

#### 2.5 Unchecked exceptions

Unchecked exceptions are not subject to the compiler's catch-or-declare requirement.

They include:

* All subclasses of `RuntimeException`.
* All subclasses of `Error`.

Example:

```
public class UncheckedExceptionExample {

    public static void main(String[] args) {
        int result = 10 / 0;
    }
}
```

This compiles successfully but throws `ArithmeticException` at runtime.

Another example:

```
String value = null;
System.out.println(value.length());
```

This throws `NullPointerException`.

#### Checked vs. unchecked exceptions

| Characteristic       | Checked                                              | Unchecked                                            |
| -------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| Hierarchy            | `Exception`, excluding `RuntimeException` subclasses | `RuntimeException` subclasses and `Error` subclasses |
| Compiler enforcement | Must catch or declare                                | No catch-or-declare requirement                      |
| Typical cause        | External or recoverable conditions                   | Programming errors or invalid application state      |
| Examples             | `IOException`, `SQLException`                        | `NullPointerException`, `IllegalArgumentException`   |

**Important:** Checked versus unchecked is determined by the exception's class hierarchy, not by whether the exception occurs at compile time or runtime. Both categories are thrown during runtime execution.

***

### 3. throw vs. throws

These keywords serve different purposes.

#### 3.1 throw

`throw` explicitly throws an exception object.

Syntax:

```
throw new IllegalArgumentException("Invalid input");
```

Example:

```
public class ThrowExample {

    static void validateAge(int age) {
        if (age < 18) {
            throw new IllegalArgumentException("Age must be at least 18");
        }

        System.out.println("Valid age");
    }

    public static void main(String[] args) {
        validateAge(15);
    }
}
```

The exception is thrown when the condition is true. Normal execution of the method stops unless the exception is caught within an applicable enclosing `try` block.

#### 3.2 throws

`throws` declares possible exceptions in a method or constructor signature.

```
import java.io.IOException;

public class ThrowsExample {

    static void readFile() throws IOException {
        throw new IOException("Unable to read file");
    }
}
```

The caller must handle or further declare the checked exception.

```
public static void main(String[] args) {
    try {
        readFile();
    } catch (IOException e) {
        System.out.println(e.getMessage());
    }
}
```

#### Comparison

| `throw`                                  | `throws`                                    |
| ---------------------------------------- | ------------------------------------------- |
| Used inside a method or constructor body | Used in a method or constructor declaration |
| Throws an exception object               | Declares possible exceptions                |
| Followed by an exception instance        | Followed by exception class names           |
| Throws one object at a time              | Can declare multiple exception types        |

Example with multiple declared exceptions:

```
void process() throws IOException, SQLException {
    // Processing logic
}
```

**Certification trap:** `throws` does not itself throw an exception. It declares the exceptions that may be propagated by the method.

***

### 4. try, catch and finally

Java provides three primary constructs for exception handling.

#### 4.1 try block

The `try` block contains code that may throw exceptions.

```
try {
    int result = 10 / 0;
}
```

A `try` block must be followed by at least one `catch` block, a `finally` block, or both.

#### 4.2 catch block

A `catch` block handles an exception thrown from the associated `try` block.

```
public class CatchExample {

    public static void main(String[] args) {
        try {
            int result = 10 / 0;
            System.out.println(result);
        } catch (ArithmeticException e) {
            System.out.println("Cannot divide by zero");
        }

        System.out.println("Program continues");
    }
}
```

Output:

```
Cannot divide by zero
Program continues
```

When an exception occurs:

1. The remaining statements in the `try` block are skipped.
2. Java searches for a compatible `catch` block.
3. The first compatible handler is selected.
4. Execution continues after the complete `try`/`catch` construct.

If no compatible handler exists, the exception propagates to the caller.

#### 4.3 finally block

A `finally` block is generally executed whether the `try` block completes normally or an exception is thrown.

```
public class FinallyExample {

    public static void main(String[] args) {
        try {
            System.out.println("Inside try");
            int result = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("Inside catch");
        } finally {
            System.out.println("Inside finally");
        }
    }
}
```

Output:

```
Inside try
Inside catch
Inside finally
```

The `finally` block is commonly used for cleanup operations.

However, try-with-resources is generally preferable for closing resources that implement `AutoCloseable`.

#### 4.4 Execution scenarios

| Scenario                               | Is `finally` executed?             |
| -------------------------------------- | ---------------------------------- |
| `try` completes normally               | Yes                                |
| Exception is caught                    | Yes                                |
| Exception is not caught and propagates | Yes, during normal stack unwinding |
| `return` executes in `try`             | Yes, before the method returns     |
| `return` executes in `catch`           | Yes, before the method returns     |
| JVM terminates abruptly                | Not guaranteed                     |

A `finally` block is not guaranteed to execute if the JVM terminates abruptly, such as through `Runtime.getRuntime().halt(...)`, or if the process is forcibly terminated.

#### 4.5 return inside finally

This is an important certification topic.

Consider:

```
public class FinallyReturnExample {

    static int calculate() {
        try {
            return 10;
        } finally {
            return 20;
        }
    }

    public static void main(String[] args) {
        System.out.println(calculate());
    }
}
```

Output:

```
20
```

The `return` statement in `finally` overrides the pending return from `try`.

The same principle applies when the `try` or `catch` block throws an exception.

```
public class FinallyExceptionExample {

    static void process() {
        try {
            throw new RuntimeException("Original exception");
        } finally {
            throw new IllegalStateException("Finally exception");
        }
    }

    public static void main(String[] args) {
        process();
    }
}
```

The exception that propagates is `IllegalStateException`. The original exception is lost as the primary propagated exception.

**Best practice:** Avoid `return`, `throw`, or other abrupt control-flow statements in `finally` because they can hide the original result or exception.

#### 4.6 finally with a return value

Consider:

```
public class FinallyValueExample {

    static int calculate() {
        int value = 10;

        try {
            return value;
        } finally {
            value = 20;
        }
    }

    public static void main(String[] args) {
        System.out.println(calculate());
    }
}
```

Output:

```
10
```

The return expression is evaluated before the `finally` block executes. Changing the local variable afterward does not change the already evaluated return value.

Compare this with a `return` inside `finally`, which would override the earlier return.

***

### 5. Catch Block Ordering

When multiple `catch` blocks are present, more specific exceptions must appear before more general exceptions.

Example:

```
public class CatchOrderingExample {

    public static void main(String[] args) {
        try {
            int result = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("Arithmetic exception");
        } catch (RuntimeException e) {
            System.out.println("Runtime exception");
        } catch (Exception e) {
            System.out.println("General exception");
        }
    }
}
```

Output:

```
Arithmetic exception
```

The first compatible `catch` block handles the exception.

#### Invalid catch ordering

```
try {
    int result = 10 / 0;
} catch (Exception e) {
    System.out.println("Exception");
} catch (ArithmeticException e) {
    System.out.println("Arithmetic");
}
```

This does not compile.

`ArithmeticException` is already covered by the preceding `Exception` handler, making the second handler unreachable.

**Certification rule:** A subclass exception must be caught before its superclass exception.

***

### 6. Multi-Catch

Java supports catching multiple unrelated exception types in a single `catch` block using the `|` operator.

```
import java.io.IOException;
import java.sql.SQLException;

public class MultiCatchExample {

    static void process() throws IOException, SQLException {
        // Processing logic
    }

    public static void main(String[] args) {
        try {
            process();
        } catch (IOException | SQLException e) {
            System.out.println("Processing failed: " + e.getMessage());
        }
    }
}
```

This avoids duplicating handling logic.

#### 6.1 Multi-catch restrictions

The exception alternatives cannot have a subclass-superclass relationship.

Invalid example:

```
try {
    // Some operation
} catch (Exception | IOException e) {
    System.out.println("Error");
}
```

This does not compile because `IOException` is already a subclass of `Exception`.

#### 6.2 Multi-catch parameter is implicitly final

Consider:

```
try {
    // Some operation
} catch (IOException | SQLException e) {
    e = new IOException(); // Compilation error
}
```

The multi-catch parameter is implicitly final and cannot be reassigned.

**Certification trap:** Multi-catch alternatives must be unrelated types, and the exception parameter cannot be reassigned.

***

### 7. Nested try Blocks

A `try` block can be nested inside another `try` block.

```
public class NestedTryExample {

    public static void main(String[] args) {
        try {
            System.out.println("Outer try");

            try {
                int result = 10 / 0;
            } catch (ArithmeticException e) {
                System.out.println("Inner catch");
            }

        } catch (Exception e) {
            System.out.println("Outer catch");
        }
    }
}
```

Output:

```
Outer try
Inner catch
```

The inner `catch` handles the exception, so it does not propagate to the outer `catch`.

If the inner block does not handle the exception, it can propagate to the enclosing `try` block.

```
try {
    try {
        throw new IllegalArgumentException("Invalid value");
    } catch (NullPointerException e) {
        System.out.println("Inner catch");
    }
} catch (IllegalArgumentException e) {
    System.out.println("Outer catch");
}
```

Output:

```
Outer catch
```

The inner handler is not compatible with `IllegalArgumentException`, so the exception propagates to the outer handler.

***

### 8. Exception Propagation

When a method throws an exception and does not handle it, the exception propagates to its caller.

Consider:

```
public class ExceptionPropagationExample {

    static void methodC() {
        int result = 10 / 0;
    }

    static void methodB() {
        methodC();
    }

    static void methodA() {
        methodB();
    }

    public static void main(String[] args) {
        try {
            methodA();
        } catch (ArithmeticException e) {
            System.out.println("Exception handled in main");
        }
    }
}
```

Output:

```
Exception handled in main
```

The propagation path is:

```
methodC()
   ↓
methodB()
   ↓
methodA()
   ↓
main()
   ↓
catch block handles exception
```

The JVM searches up the call stack until it finds a compatible handler.

If no handler is found, the thread terminates after the uncaught exception is reported.

#### 8.1 Stack trace

A stack trace identifies the sequence of method calls associated with an exception.

```
try {
    methodA();
} catch (Exception e) {
    e.printStackTrace();
}
```

Useful methods:

```
e.getMessage();
e.getCause();
e.getStackTrace();
e.printStackTrace();
```

#### 8.2 Checked exception propagation

Checked exceptions must be handled or declared at each relevant method boundary.

```
import java.io.IOException;

class ExceptionPropagation {

    static void methodC() throws IOException {
        throw new IOException("File error");
    }

    static void methodB() throws IOException {
        methodC();
    }

    static void methodA() throws IOException {
        methodB();
    }

    public static void main(String[] args) {
        try {
            methodA();
        } catch (IOException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

Every intermediate method declares `IOException` because it does not handle the exception.

#### 8.3 Precise rethrow

Java can infer a more specific set of checked exceptions when an exception caught by a method is rethrown without reassignment.

```
import java.io.IOException;
import java.sql.SQLException;

public class PreciseRethrowExample {

    static void process() throws IOException, SQLException {
        try {
            // Operation that may throw either exception
        } catch (Exception e) {
            throw e;
        }
    }
}
```

The compiler can determine that the rethrown exception can only be `IOException` or `SQLException`, assuming those are the checked exceptions that can arise from the `try` block.

Therefore, the method does not need to declare the broader `Exception` type.

This is known as precise rethrow analysis.

***

### 9. Try-With-Resources

Try-with-resources provides automatic resource management.

It is designed for resources that implement `AutoCloseable`.

Examples include:

* `FileInputStream`
* `FileOutputStream`
* `BufferedReader`
* `Connection`
* `Statement`
* `ResultSet`

#### 9.1 Basic syntax

```
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class TryWithResourcesExample {

    public static void main(String[] args) {
        try (BufferedReader reader =
                     new BufferedReader(new FileReader("data.txt"))) {

            System.out.println(reader.readLine());

        } catch (IOException e) {
            System.out.println("File operation failed");
        }
    }
}
```

The resource is automatically closed when execution leaves the `try` block, whether execution completes normally or an exception occurs.

You do not need to explicitly call `close()`.

#### 9.2 AutoCloseable

`AutoCloseable` is an interface in `java.lang`.

Its essential contract is:

```
public interface AutoCloseable {
    void close() throws Exception;
}
```

A resource implementing `AutoCloseable` can be used in a try-with-resources statement.

`Closeable`, from `java.io`, extends `AutoCloseable` and narrows the `close()` method's declared exception to `IOException`.

#### 9.3 Multiple resources

Multiple resources can be declared in a single try-with-resources statement.

```
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;

public class MultipleResourcesExample {

    public static void main(String[] args) {
        try (
            BufferedReader reader =
                new BufferedReader(new FileReader("input.txt"));
            FileWriter writer =
                new FileWriter("output.txt")
        ) {
            writer.write(reader.readLine());

        } catch (IOException e) {
            System.out.println("I/O error");
        }
    }
}
```

Resources are closed in the reverse order of their declaration.

For the above example:

1. `writer` is closed first.
2. `reader` is closed second.

**Certification trap:** Resources are initialized from left to right and closed from right to left.

#### 9.4 Resource initialization failure

Suppose multiple resources are declared:

```
try (
    ResourceOne first = new ResourceOne();
    ResourceTwo second = new ResourceTwo()
) {
    // Processing
}
```

If initialization of `second` fails:

* `first` has already been initialized.
* `second` is not successfully initialized.
* `first` is still closed automatically.

Resources that were successfully initialized are closed even when a later resource fails to initialize.

#### 9.5 Effectively final resources

Since Java 9, an existing final or effectively final variable can be used directly as a resource.

```
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class ExistingResourceExample {

    public static void main(String[] args) throws IOException {
        BufferedReader reader =
            new BufferedReader(new FileReader("data.txt"));

        try (reader) {
            System.out.println(reader.readLine());
        }
    }
}
```

The variable must be final or effectively final.

This is invalid:

```
BufferedReader reader =
    new BufferedReader(new FileReader("data.txt"));

reader = new BufferedReader(new FileReader("another.txt"));

try (reader) {
    // Compilation error
}
```

The variable is not effectively final because it was reassigned.

***

### 10. Suppressed Exceptions

One of the most important try-with-resources concepts is suppressed exceptions.

Consider:

```
class MyResource implements AutoCloseable {

    void execute() {
        throw new RuntimeException("Execution failed");
    }

    @Override
    public void close() {
        throw new RuntimeException("Closing failed");
    }
}
```

Now use the resource:

```
public class SuppressedExceptionExample {

    public static void main(String[] args) {
        try (MyResource resource = new MyResource()) {
            resource.execute();
        } catch (Exception e) {
            System.out.println(e.getMessage());

            for (Throwable suppressed : e.getSuppressed()) {
                System.out.println(suppressed.getMessage());
            }
        }
    }
}
```

Output:

```
Execution failed
Closing failed
```

The exception thrown by `execute()` is the primary exception.

The exception thrown by `close()` is attached to the primary exception as a suppressed exception.

Retrieve suppressed exceptions using:

```
Throwable[] suppressed = e.getSuppressed();
```

#### 10.1 Multiple suppressed exceptions

If several resources fail during closing, their close exceptions can be suppressed on the primary exception.

Resources are closed in reverse declaration order.

#### 10.2 What if the try block completes normally?

If the body completes normally but resource closing throws an exception, the closing exception is propagated.

For example:

```
try (MyResource resource = new MyResource()) {
    System.out.println("Processing");
}
```

If `close()` throws and the body does not throw, the close exception becomes the primary exception.

#### 10.3 What if multiple resources fail during closing?

If the body completes normally and multiple resources throw exceptions while closing:

* The exception from the first resource whose `close()` fails becomes the primary exception.
* Exceptions from subsequent close operations are suppressed.
* Closing continues for the remaining initialized resources.

**Important distinction:** Suppressed exceptions are not the same as exception causes. A cause represents an underlying reason; a suppressed exception is another failure associated with the primary exception.

***

### 11. Try-With-Resources vs. finally

Both mechanisms can be used for cleanup, but try-with-resources provides more reliable resource management.

| Characteristic                      | `finally`               | Try-with-resources |
| ----------------------------------- | ----------------------- | ------------------ |
| Automatic resource closing          | No                      | Yes                |
| Requires `AutoCloseable`            | No                      | Yes                |
| Closing multiple resources          | Manual                  | Automatic          |
| Reverse-order closing               | Must implement manually | Built in           |
| Suppressed exception handling       | Must implement manually | Built in           |
| Recommended for closeable resources | Less preferred          | Preferred          |

Traditional `finally` example:

```
BufferedReader reader = null;

try {
    reader = new BufferedReader(new FileReader("data.txt"));
    System.out.println(reader.readLine());
} catch (IOException e) {
    System.out.println("Read failed");
} finally {
    if (reader != null) {
        try {
            reader.close();
        } catch (IOException e) {
            System.out.println("Close failed");
        }
    }
}
```

Equivalent try-with-resources:

```
try (BufferedReader reader =
         new BufferedReader(new FileReader("data.txt"))) {

    System.out.println(reader.readLine());

} catch (IOException e) {
    System.out.println("File operation failed");
}
```

The second approach is simpler and preserves primary exceptions through suppression.

***

### 12. Custom Exceptions

Applications can define their own exception types to represent domain-specific failures.

A custom exception can be checked or unchecked.

#### 12.1 Custom checked exception

Extend `Exception` directly or through another checked exception class.

```
public class InsufficientBalanceException extends Exception {

    public InsufficientBalanceException(String message) {
        super(message);
    }
}
```

Usage:

```
public class BankAccount {

    private double balance = 500;

    public void withdraw(double amount)
            throws InsufficientBalanceException {

        if (amount > balance) {
            throw new InsufficientBalanceException(
                "Insufficient account balance"
            );
        }

        balance -= amount;
    }
}
```

Because `InsufficientBalanceException` is checked, callers must catch or declare it.

#### 12.2 Custom unchecked exception

Extend `RuntimeException`.

```
public class InvalidAccountStateException extends RuntimeException {

    public InvalidAccountStateException(String message) {
        super(message);
    }
}
```

Usage:

```
public void validateAccount(boolean active) {
    if (!active) {
        throw new InvalidAccountStateException(
            "Account is inactive"
        );
    }
}
```

The caller is not required to catch or declare this exception.

#### 12.3 Choosing checked or unchecked exceptions

| Type                | Typical use                                                                                            |
| ------------------- | ------------------------------------------------------------------------------------------------------ |
| Checked exception   | A caller is expected to handle or recover from a condition.                                            |
| Unchecked exception | The condition generally represents invalid usage, programming errors, or an invalid application state. |

The decision should reflect the API contract and expected caller behavior.

***

### 13. Exception Chaining

Exception chaining allows an exception to preserve another exception as its cause.

This is useful when translating low-level exceptions into application-specific exceptions.

Example:

```
import java.io.IOException;

public class ExceptionChainingExample {

    static void loadConfiguration() {
        try {
            throw new IOException("Configuration file not found");
        } catch (IOException e) {
            throw new IllegalStateException(
                "Unable to initialize application",
                e
            );
        }
    }

    public static void main(String[] args) {
        try {
            loadConfiguration();
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
            System.out.println(e.getCause().getMessage());
        }
    }
}
```

Output:

```
Unable to initialize application
Configuration file not found
```

The original `IOException` is preserved as the cause.

#### 13.1 Cause-related methods

```
Throwable cause = e.getCause();
```

The `getCause()` method retrieves the underlying cause.

The `initCause()` method can set a cause when it has not already been initialized:

```
RuntimeException exception =
    new RuntimeException("Application failure");

exception.initCause(new IOException("I/O failure"));
```

The cause cannot be initialized again after it has already been set.

Many exception classes also provide constructors that accept a cause directly.

**Certification distinction:**

* `getCause()` retrieves the underlying cause.
* `getSuppressed()` retrieves exceptions suppressed during resource closing or through explicit suppression.
* `getMessage()` retrieves the exception's detail message.

***

### 14. Common Java Exceptions

You should recognize common exceptions and understand the situations that cause them.

#### 14.1 Runtime exceptions

| Exception                        | Typical cause                                                 |
| -------------------------------- | ------------------------------------------------------------- |
| `NullPointerException`           | Accessing a member through a null reference.                  |
| `ArithmeticException`            | Integer division by zero.                                     |
| `ClassCastException`             | Invalid runtime type cast.                                    |
| `ArrayIndexOutOfBoundsException` | Accessing an invalid array index.                             |
| `NumberFormatException`          | Converting an invalid string to a numeric value.              |
| `IllegalArgumentException`       | Passing an inappropriate argument.                            |
| `IllegalStateException`          | Calling a method when an object is in an invalid state.       |
| `UnsupportedOperationException`  | Calling an operation that an implementation does not support. |
| `NoSuchElementException`         | Requesting an element that is unavailable.                    |

#### 14.2 Examples

**NullPointerException**

```
String value = null;
System.out.println(value.length());
```

**ArithmeticException**

```
int result = 10 / 0;
```

**ClassCastException**

```
Object value = "Java";
Integer number = (Integer) value;
```

**ArrayIndexOutOfBoundsException**

```
int[] values = {10, 20};
System.out.println(values[2]);
```

**NumberFormatException**

```
int number = Integer.parseInt("Java");
```

**IllegalArgumentException**

```
void setAge(int age) {
    if (age < 0) {
        throw new IllegalArgumentException("Age cannot be negative");
    }
}
```

#### 14.3 Other important exception types

| Exception                | Typical scenario                                                                                      |
| ------------------------ | ----------------------------------------------------------------------------------------------------- |
| `IOException`            | Input/output operation failure.                                                                       |
| `FileNotFoundException`  | Requested file cannot be found or opened.                                                             |
| `SQLException`           | Database access or SQL operation failure.                                                             |
| `InterruptedException`   | A thread is interrupted while performing an interruptible operation.                                  |
| `ClassNotFoundException` | An application attempts to load a class that cannot be found through the requested loading mechanism. |
| `NumberFormatException`  | Invalid numeric string conversion.                                                                    |

Remember that `NumberFormatException` is a subclass of `IllegalArgumentException`, which is a subclass of `RuntimeException`.

***

### 15. Exceptions During Class Initialization

Exceptions can occur during static field initialization or static initializer blocks.

Consider:

```
public class InitializationExample {

    static {
        int value = 10 / 0;
    }

    public static void main(String[] args) {
        System.out.println("Application started");
    }
}
```

The class initialization fails.

An exception that escapes a static initializer is reported through `ExceptionInInitializerError` when the original throwable is not already an `Error`.

If the class initialization fails, the class is marked erroneous for that class loader. Subsequent attempts to initialize or use it can result in `NoClassDefFoundError`.

Important distinction:

* `ExceptionInInitializerError` indicates a failure during class initialization.
* `NoClassDefFoundError` can occur on a later attempt to use a class whose initialization previously failed.

This is different from `ClassNotFoundException`, which is a checked exception associated with an attempt to load a class by name.

***

### 16. Assertions and AssertionError

Assertions are a language feature for checking assumptions during development.

They are not a replacement for ordinary exception handling or input validation.

Syntax:

```
assert condition;
```

Or:

```
assert condition : "Error message";
```

Example:

```
public class AssertionExample {

    public static void main(String[] args) {
        int age = -5;

        assert age >= 0 : "Age cannot be negative";

        System.out.println(age);
    }
}
```

Assertions are disabled by default and must be enabled at runtime.

```
java -ea AssertionExample
```

When enabled, a failed assertion throws `AssertionError`.

Important points:

* `AssertionError` is an `Error`, not an `Exception`.
* Assertions are disabled by default.
* Use assertions for internal assumptions and invariants.
* Do not use assertions to validate public method arguments or external input.

***

### 17. Exception Handling and Method Overriding

Exception declarations are also relevant to inheritance and overriding.

When overriding a method:

* An overriding method cannot introduce a broader checked exception than the overridden method declares.
* It can declare the same checked exception.
* It can declare a narrower checked exception.
* It can omit checked exceptions entirely.
* It can declare unchecked exceptions without the same restriction.

Example:

```
import java.io.IOException;

class Parent {

    void process() throws IOException {
    }
}

class Child extends Parent {

    @Override
    void process() throws IOException {
    }
}
```

This is valid.

A narrower checked exception is also allowed:

```
import java.io.FileNotFoundException;

class Child extends Parent {

    @Override
    void process() throws FileNotFoundException {
    }
}
```

This is valid because `FileNotFoundException` extends `IOException`.

But this is invalid:

```
import java.sql.SQLException;

class Child extends Parent {

    @Override
    void process() throws SQLException {
    }
}
```

`SQLException` is not a subclass of `IOException`, so the overriding method introduces an incompatible checked exception.

**Certification trap:** The restriction applies to checked exceptions. An overriding method can declare unchecked exceptions regardless of the checked exceptions declared by the parent method.

***

### 18. Common Certification Traps

Review these rules carefully when analyzing code and predicting compilation or runtime behavior.

| Topic                      | Rule to remember                                                       |
| -------------------------- | ---------------------------------------------------------------------- |
| Exception hierarchy        | `Throwable` is the root of both `Exception` and `Error`.               |
| Checked exceptions         | Must be caught or declared.                                            |
| Unchecked exceptions       | Include `RuntimeException` and `Error` subclasses.                     |
| `throw`                    | Throws an exception object.                                            |
| `throws`                   | Declares possible exceptions.                                          |
| Catch ordering             | Subclasses must appear before superclasses.                            |
| Multi-catch                | Alternatives cannot have a subclass-superclass relationship.           |
| Multi-catch variable       | Cannot be reassigned.                                                  |
| Finally                    | Generally executes during normal completion and exception propagation. |
| Return in finally          | Overrides an earlier return or pending exception.                      |
| Return in try              | Return expression is evaluated before finally executes.                |
| Exception propagation      | Continues up the call stack until a handler is found.                  |
| Try-with-resources         | Resources close automatically.                                         |
| Resource order             | Initialized left to right, closed right to left.                       |
| Suppressed exceptions      | Closing failures can be attached to the primary exception.             |
| Effectively final resource | Existing resource variables can be used since Java 9.                  |
| Custom checked exception   | Usually extends `Exception`.                                           |
| Custom unchecked exception | Usually extends `RuntimeException`.                                    |
| Exception cause            | Retrieved using `getCause()`.                                          |
| Suppressed exceptions      | Retrieved using `getSuppressed()`.                                     |
| Assertion failure          | Throws `AssertionError`.                                               |
| Class initialization       | Can fail with `ExceptionInInitializerError`.                           |
| Subsequent class use       | May fail with `NoClassDefFoundError` after initialization failure.     |
| Overriding                 | Cannot broaden checked exceptions declared by the parent method.       |

#### 18.1 A combined execution example

Consider:

```
public class CombinedExceptionExample {

    static int process() {
        try {
            System.out.println("A");
            return 10;
        } catch (Exception e) {
            System.out.println("B");
            return 20;
        } finally {
            System.out.println("C");
        }
    }

    public static void main(String[] args) {
        System.out.println(process());
    }
}
```

Output:

```
A
C
10
```

Explanation:

1. The `try` block executes and prints `A`.
2. The return expression `10` is evaluated.
3. The `finally` block executes and prints `C`.
4. No return statement in `finally` overrides the pending return.
5. The method returns `10`.

***

### 19. Practical Development Considerations

Beyond certification rules, good exception-handling practices are important in production Java applications.

#### 19.1 Avoid swallowing exceptions

Avoid empty catch blocks:

```
try {
    process();
} catch (Exception e) {
    // Ignored
}
```

An ignored exception can hide failures and make debugging difficult.

Handle the failure, log useful context, or propagate it appropriately.

#### 19.2 Catch specific exceptions

Prefer:

```
try {
    readFile();
} catch (IOException e) {
    // Handle file operation failure
}
```

over unnecessarily broad exception handling.

Catch `Exception` or `Throwable` only when there is a clear reason and a suitable recovery strategy.

#### 19.3 Preserve the original cause

When translating exceptions, retain the original cause:

```
try {
    repository.save(entity);
} catch (SQLException e) {
    throw new IllegalStateException("Unable to save entity", e);
}
```

Do not discard the original exception if it contains useful diagnostic information.

#### 19.4 Do not use exceptions for ordinary control flow

Exceptions should represent exceptional conditions rather than routine branching.

For example, validate a value before processing it instead of relying on an exception for expected input conditions.

#### 19.5 Handle thread interruption correctly

`InterruptedException` is a checked exception.

If a method cannot propagate it, it may need to restore the interrupt status:

```
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}
```

This preserves the interruption signal for higher-level code.

This topic is especially relevant when studying multithreading.

***

### 20. Official References

Use the following official documentation to verify API contracts and language rules.

* [Java Language Specification – Exceptions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-11.html)
* [Java Language Specification – Statements](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
* [Java API – Throwable](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Throwable.html)
* [Java API – Exception](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Exception.html)
* [Java API – RuntimeException](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/RuntimeException.html)
* [Java API – AutoCloseable](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/AutoCloseable.html)
* [Java API – Closeable](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/Closeable.html)

***

### 21. Study Checklist

Before moving to the next domain, ensure you can:

* Explain the `Throwable` hierarchy.
* Differentiate checked exceptions, unchecked exceptions, and errors.
* Identify whether a given exception requires handling or declaration.
* Explain the difference between `throw` and `throws`.
* Predict the execution order of `try`, `catch`, and `finally`.
* Determine the result when `return` or `throw` appears in `finally`.
* Identify unreachable catch blocks.
* Apply multi-catch restrictions.
* Trace exception propagation through multiple methods.
* Understand precise rethrow behavior.
* Explain automatic resource closing.
* Determine resource initialization and closing order.
* Identify primary and suppressed exceptions.
* Use existing effectively final resources in try-with-resources.
* Create checked and unchecked custom exceptions.
* Explain exception chaining.
* Recognize common Java exceptions and their causes.
* Understand class initialization failures.
* Explain assertion behavior and `AssertionError`.
* Apply checked-exception rules when overriding methods.

**Next domain:** Implementing Program Flow Control Using Decision and Looping Constructs.
