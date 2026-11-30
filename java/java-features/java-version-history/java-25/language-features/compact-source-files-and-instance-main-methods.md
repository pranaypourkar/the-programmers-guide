# Compact Source Files and Instance Main Methods

**JEP:** 512\
**Status:** Final\
**Introduced:** Java 21 (Preview)\
**Finalized:** Java 25\
**Preview history:**

* Java 21 — JEP 445: Unnamed Classes and Instance Main Methods
* Java 22 — JEP 463: Implicitly Declared Classes and Instance Main Methods
* Java 23 — JEP 477: Implicitly Declared Classes and Instance Main Methods
* Java 24 — JEP 495: Simple Source Files and Instance Main Methods
* Java 25 — JEP 512: Compact Source Files and Instance Main Methods

***

### 1. Overview

Java 25 makes it possible to write small Java programs without explicitly declaring a class or using the traditional `public static void main(String[] args)` entry point.

The feature introduces two related capabilities:

1. **Compact source files** — source files can declare fields and methods without enclosing them in an explicit class declaration.
2. **Instance main methods** — the program entry point can be an instance method, does not need to be `public`, and does not need to accept command-line arguments.

Compact source files are intended for small standalone programs, learning exercises, scripts, and simple utilities. They are not a replacement for conventional classes in production application architecture.

Java 25 also provides `java.lang.IO`, a simple API for basic console input and output.

### 2. Problem Statement

A traditional Java program requires several language concepts before it can execute even a single statement.

For example:

```
public class HelloWorld {

    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

A beginner must understand several concepts immediately:

* Class declarations
* Access modifiers
* The `static` keyword
* The `String[]` argument
* The relationship between classes and objects

These constructs are important for building maintainable applications, but they introduce unnecessary complexity for small programs.

There is also a practical inconvenience when writing small command-line utilities or experimenting with Java APIs: a class declaration and traditional static entry point are required even when the program does not need them.

Java 25 reduces this initial complexity while retaining the existing Java language and object model.

### 3. What's New in Java 25

#### 3.1 Compact Source Files

A compact source file allows methods and fields to be declared without an explicit class declaration.

Traditional source file:

```
public class HelloWorld {

    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

Compact source file:

```
void main() {
    System.out.println("Hello, World!");
}
```

The compiler treats the unenclosed members as members of an implicitly declared class.

This is not a separate scripting language. The source file still follows Java language rules, and the compiler generates a class file.

#### 3.2 Implicitly Declared Class

When the compiler encounters a compact source file, it implicitly declares a top-level class containing the fields and methods in that file.

Important characteristics:

* It is a `final` top-level class.
* It belongs to the unnamed package.
* It extends `java.lang.Object`.
* It does not implement interfaces.
* It has a default constructor with no parameters.
* It cannot declare additional constructors.
* Its fields and methods become members of the implicitly declared class.
* It must contain a launchable `main` method.

For example:

```
String greeting = "Hello, Java 25!";

String getGreeting() {
    return greeting;
}

void main() {
    System.out.println(getGreeting());
}
```

Conceptually, the compiler treats the members as belonging to an implicitly declared class.

The generated class name is an implementation detail. Source code cannot refer to the implicitly declared class by name.

#### 3.3 Instance Main Methods

Java 25 expands the accepted forms of the application entry point.

Traditional entry point:

```
public static void main(String[] args) {
    System.out.println("Application started");
}
```

Java 25 instance entry point:

```
void main() {
    System.out.println("Application started");
}
```

The `main` method can now:

* Be an instance method instead of `static`.
* Use package access, `protected`, or `public` access.
* Omit the `String[]` parameter.
* Use a `String[]` parameter when command-line arguments are needed.

A launchable main method must return `void`. Private methods are not valid launchable entry points.

The same entry-point flexibility is available to ordinary explicitly declared classes, not only compact source files.

<details>

<summary>Why Private methods are not valid launchable entry points ?</summary>

Private methods are not valid launchable entry points because the external runtime environment, operating system, or framework invokes the entry point from outside the class and `private` visibility explicitly blocks outside callers from accessing or executing that method.

\
1\. Access Control Enforcement

* JVM / CLR (Java, C#): When you launch a program, the Virtual Machine or Common Language Runtime acts as an external caller trying to invoke `Main` (or `main`). Because `private` restricts visibility strictly to the declaring class itself, the runtime's method lookup rejects it with an access violation or "Main method not found" error.
* Frameworks & IDEs (JUnit, Spring, Android): Test runners, dependency injection containers, and OS lifecycle managers discover and invoke entry points (like `@Test` methods or Activity callbacks) from outside your class. Making them `private` signals that they are internal helpers, not part of the public contract the framework is allowed to trigger.

2\. Encapsulation & Intent

* Contract clarity: An entry point is a public interface between your application and the host environment. Marking a method `private` tells both the compiler and other developers that the method is an implementation detail subject to change, not a stable hook for external execution.
* Dead-code elimination: Compilers and linkers frequently inline, rename, or strip unused `private` methods during optimization. If a runtime allowed private entry points, aggressive optimization could remove the entry point entirely because no internal code calls it.

</details>

#### 3.4 Automatic Import of the java.base Module

Every compact source file automatically imports, on demand, all public top-level classes and interfaces in packages exported by the `java.base` module.

This is equivalent to:

```
import module java.base;
```

As a result, common Java APIs such as `List`, `Map`, `Stream`, and `Collectors` can be used without explicit imports in compact source files.

Example:

```
void main() {
    List<String> names = List.of("Alice", "Bob", "Charlie");

    names.forEach(System.out::println);
}
```

This automatic import applies to compact source files. It does not mean that every ordinary Java source file automatically imports the entire `java.base` module.

#### 3.5 java.lang.IO for Basic Console I/O

Java 25 provides `java.lang.IO` with simple methods for basic line-oriented console interaction.

Common methods include:

<table data-header-hidden><thead><tr><th width="298.5"></th><th></th></tr></thead><tbody><tr><td>Method</td><td>Purpose</td></tr><tr><td><code>IO.println(Object)</code></td><td>Prints a value followed by a line terminator</td></tr><tr><td><code>IO.print(Object)</code></td><td>Prints a value</td></tr><tr><td><code>IO.readln(String)</code></td><td>Displays a prompt and reads a line from the console</td></tr></tbody></table>

Example:

```
void main() {
    String name = IO.readln("Enter your name: ");
    IO.println("Hello, " + name);
}
```

The `IO` class is in `java.lang`, so it is implicitly available in every source file.

However, its static methods are not automatically imported. Use `IO.println(...)` or explicitly import the required static methods.

The `IO` API is intended for simple console interaction. It is not a replacement for production-grade input handling, structured logging, or application I/O abstractions.

### 4. How It Works

#### 4.1 Compilation of a Compact Source File

Consider the following source file named `HelloWorld.java`:

```
void main() {
    IO.println("Hello, Java 25!");
}
```

Run it directly:

```
java HelloWorld.java
```

The Java launcher compiles the source file and executes the generated class.

You can also compile and execute it explicitly:

```
javac HelloWorld.java
java HelloWorld
```

The compiler chooses a class name based on the source file name as an implementation detail. The implicitly declared class cannot be referenced by that name in Java source code.

#### 4.2 Main Method Selection

Java 25 supports two forms of launchable main methods:

```
void main(String[] args) {
    // Entry point with command-line arguments
}
```

```
void main() {
    // Entry point without command-line arguments
}
```

The methods can be either static or instance methods.

The launcher follows this selection order:

1. It looks for an accessible `main` method with a single `String[]` parameter and a `void` return type.
2. If none is available, it looks for an accessible `main` method with no parameters and a `void` return type.
3. If neither is available, the launcher reports an error.

A `String...` parameter is equivalent to `String[]` for this purpose.

If the selected method is static, the launcher invokes it directly.

If the selected method is an instance method, the launcher first creates an instance of the class using its default constructor, then invokes the method on that instance.

For a compact source file, this is the implicitly declared class and its default no-argument constructor.

#### 4.3 Instance State and Methods

Because the entry point can be an instance method, other instance members can be used without declaring them as static.

```
private final String applicationName = "Order Processor";

private void printApplicationName() {
    IO.println(applicationName);
}

void main() {
    printApplicationName();
}
```

This is useful for small programs that need a little state or helper behavior without introducing an explicit class declaration.

#### 4.4 Evolving into a Conventional Class

A compact source file can evolve into a conventional Java class by wrapping its members in an explicit class declaration.

Compact source file:

```
String greeting = "Hello";

void main() {
    IO.println(greeting);
}
```

Conventional class:

```
public class HelloWorld {

    private final String greeting = "Hello";

    public static void main(String[] args) {
        HelloWorld application = new HelloWorld();
        application.run();
    }

    private void run() {
        System.out.println(greeting);
    }
}
```

This allows developers to introduce explicit class structure when the program grows and requires clearer encapsulation or reuse.

### 5. Practical Use Cases

#### 5.1 Small Command-Line Utilities

Compact source files are useful for small operational utilities that do not need a complete application structure.

Example: calculating a percentage.

```
void main() {
    double amount = 1250.0;
    double percentage = 15.0;

    double result = amount * percentage / 100;

    IO.println("Calculated amount: " + result);
}
```

Run directly:

```
java PercentageCalculator.java
```

#### 5.2 Learning and Experimentation

Developers can experiment with Java APIs without creating a class and traditional main method for every small example.

```
void main() {
    List<String> services = List.of(
        "account-service",
        "payment-service",
        "notification-service"
    );

    services.stream()
        .filter(service -> service.contains("service"))
        .forEach(IO::println);
}
```

#### 5.3 Data Inspection and Transformation

Compact source files can be used for quick data transformations and inspection tasks.

```
void main() {
    List<Integer> transactionAmounts = List.of(
        100, 250, 500, 750, 1000
    );

    int total = transactionAmounts.stream()
        .mapToInt(Integer::intValue)
        .sum();

    IO.println("Total transaction amount: " + total);
}
```

#### 5.4 Quick Backend Development Experiments

Backend engineers can use compact source files to experiment with Java APIs, serialization, collections, date/time operations, and simple transformations before integrating the logic into a Spring Boot service.

For example:

```
void main() {
    List<String> transactionIds = List.of(
        "TXN-1001",
        "TXN-1002",
        "TXN-1003"
    );

    transactionIds.stream()
        .map(String::toUpperCase)
        .forEach(IO::println);
}
```

This is suitable for isolated experimentation, not for implementing production service components.

### 6. Advantages

* **Less boilerplate:** Small programs no longer require an explicit class declaration.
* **Simpler entry point:** `main` does not need to be static or accept command-line arguments.
* **Natural instance members:** Helper methods and fields can be instance members without requiring static declarations.
* **Faster experimentation:** Small Java examples and utilities can be created and executed quickly.
* **Smooth learning progression:** Developers can introduce classes, packages, and modules as their programs become more complex.
* **Standard Java semantics:** Compact source files use the existing Java language and compilation model.

### 7. Limitations and Considerations

#### 7.1 Intended for Small Programs

Compact source files are designed for standalone programs and small experiments.

For production applications, explicit classes provide clearer boundaries, encapsulation, reuse, and maintainability.

#### 7.2 Implicitly Declared Class Restrictions

The implicitly declared class:

* Is final.
* Is in the unnamed package.
* Cannot implement interfaces.
* Cannot be referenced by name from source code.
* Has only a default no-argument constructor.
* Cannot declare additional constructors.

These restrictions make compact source files unsuitable for reusable domain models or application components.

#### 7.3 Package and Module Boundaries

Compact source files belong to the unnamed package and unnamed module.

They are not a replacement for package declarations, module descriptors, or explicit dependency management in larger applications.

<details>

<summary>What is unnamed package and unnamed module in java ?</summary>

Both the unnamed package and the unnamed module are default "catch-all" containers the compiler uses when you don't explicitly declare a `package` or `module-info.java`.\
They keep simple programs friction-free by eliminating boilerplate, while defining strict boundaries on what other code can see or access your file.

1\. The Unnamed Package (Default Package)\
Whenever a `.java` file omits a `package com.example;` declaration at the top, Java automatically places its classes into the unnamed package.

* Who belongs here: All classes in `.java` files without a `package` statement (including compact source files).
* Visibility: Classes in the unnamed package can freely see and call other classes in the unnamed package within the same classpath.
* The Catch (One-Way Door): Named packages cannot `import` classes from the unnamed package. Once you organize code into real packages, you cannot reference code left in the unnamed package—it is strictly meant for small scripts, prototypes, and learning.

2\. The Unnamed Module\
Introduced with the Java Platform Module System (JPMS) in Java 9, the unnamed module is the automatic home for all code loaded from the traditional classpath rather than the module path.

* Who belongs here: Every class compiled without a `module-info.java` descriptor—including everything in the unnamed package.
* Access Rules:
  * Reads everything: The unnamed module automatically reads all other modules (both standard Java modules like `java.base` and any named modules on the module path). You don't have to declare `requires` statements.
  * Exports everything: It exposes all of its packages to other unnamed modules on the classpath.
* The Catch (Isolation from Named Modules): Named modules (those with a `module-info.java`) cannot read the unnamed module. Because compact source files sit in the unnamed module, they can easily consume external libraries, but modularized libraries cannot directly depend on them.

</details>

#### 7.4 Main Method Selection

When both supported main method forms are present, the launcher prioritizes the method accepting `String[]` over the no-argument form.

Avoid defining multiple competing entry points unless the selection behavior is intentional and clear.

#### 7.5 Console I/O Is Not a Production I/O Abstraction

`java.lang.IO` is intended for basic console input and output.

Production backend applications should continue to use appropriate logging frameworks, request handling abstractions, configuration management, and established I/O APIs.

#### 7.6 IDE and Build Tool Support

Use a Java 25-compatible JDK and tooling when working with this feature.

For Maven projects, the compiler release should be configured for Java 25:

```
<properties>
    <maven.compiler.release>25</maven.compiler.release>
</properties>
```

No preview flag is required for JEP 512 when compiling with Java 25 or later.

### 8. Compatibility and Migration

#### Java 21 to Java 24

The feature was available through preview releases:

| Java Version | JEP     | Status  |
| ------------ | ------- | ------- |
| Java 21      | JEP 445 | Preview |
| Java 22      | JEP 463 | Preview |
| Java 23      | JEP 477 | Preview |
| Java 24      | JEP 495 | Preview |
| Java 25      | JEP 512 | Final   |

Preview versions required preview enablement when compiling and running code.

#### Java 25

From Java 25 onward:

* Compact source files are a permanent language feature.
* Instance main methods are permanent.
* No `--enable-preview` flag is required for these features.
* The `java.lang.IO` class is available for basic console I/O.
* The `IO` class is in `java.lang`, and its static methods are not implicitly imported.

#### Migration Recommendation

Existing Java applications do not need to migrate to compact source files.

Continue using conventional classes and entry points for production applications. Adopt compact source files selectively for standalone utilities, experiments, and examples where the reduced boilerplate is beneficial.

### 9. Summary

Compact Source Files and Instance Main Methods make Java more approachable for small programs without introducing a separate programming model.

Java 25 allows developers to:

* Write methods and fields without an explicit class declaration.
* Use instance `main` methods.
* Omit the `String[]` argument when it is not needed.
* Use the automatically imported `java.base` APIs in compact source files.
* Perform basic console I/O through `java.lang.IO`.

For backend engineers, the primary value is faster experimentation and lightweight utilities. Conventional classes, packages, and application architecture remain the recommended approach for production services.

### 10. References

* [JEP 512 — Compact Source Files and Instance Main Methods](https://openjdk.org/jeps/512)
* [JEP 445 — Unnamed Classes and Instance Main Methods (Java 21 Preview)](https://openjdk.org/jeps/445)
* [Java 25 Language Guide — Compact Source Files and Instance Main Methods](https://docs.oracle.com/en/java/javase/25/language/compact-source-files-instance-main-methods.html)
* [Java Language Changes by Release](https://docs.oracle.com/en/java/javase/25/language/java-language-changes-release.html)
* [Java SE 25 API — java.lang.IO](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/IO.html)
