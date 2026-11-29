# Launch Multi-File Source-Code Programs

> **JEP:** 458\
> **Introduced:** Java 22\
> **Status in Java 25:** Final\
> **Category:** Language Features / Java Launcher

### 1. Overview

Java 11 introduced the ability to launch a single Java source file directly without explicitly compiling it first.

For example:

```
java HelloWorld.java
```

However, this capability was initially limited when applications depended on other Java source files. Developers had to compile dependencies separately or manage class files before launching the application.

Java 22 introduced **Launch Multi-File Source-Code Programs (JEP 458)**, extending the source-file launcher to support launching applications that depend on other Java source files.

The launcher can now locate, compile and execute dependent source files automatically when they are referenced by the main program.

This simplifies the development and execution of small Java applications without requiring a traditional build process.

### 2. Problem Statement

Consider a simple application containing two Java source files.

**HelloWorld.java**

```
public class HelloWorld {

    public static void main(String[] args) {
        GreetingService service = new GreetingService();
        service.greet();
    }
}
```

**GreetingService.java**

```
public class GreetingService {

    public void greet() {
        System.out.println("Hello from Java!");
    }
}
```

#### Before Java 22

The source-file launcher could execute the main source file directly:

```
java HelloWorld.java
```

However, the dependent `GreetingService.java` source file was not automatically compiled and loaded by the launcher.

Developers had to compile the dependent classes first:

```
javac GreetingService.java
java HelloWorld.java
```

Alternatively, they could compile all source files together:

```
javac HelloWorld.java GreetingService.java
java HelloWorld
```

This introduced additional steps when working with small multi-file applications.

### 3. What's New in Java 25

Java 22 enhanced the source-file launcher to support dependencies between source files.

The same application can now be executed directly:

```
java HelloWorld.java
```

The launcher identifies the dependency on `GreetingService`, locates the corresponding source file, compiles it and makes the resulting class available to the application.

No separate compilation step is required for the dependent source file.

#### 3.1 Automatic Source Dependency Resolution

When launching a source file, the Java launcher can resolve dependencies by searching the source path.

For example:

```
project/
├── HelloWorld.java
└── GreetingService.java
```

Execute:

```
java HelloWorld.java
```

The launcher:

1. Reads the main source file.
2. Identifies referenced classes.
3. Searches for corresponding source files.
4. Compiles the required source files.
5. Executes the application.

This allows developers to organize simple Java applications across multiple source files without introducing a separate build step.

#### 3.2 Source Path Configuration

The `--source-path` option allows developers to specify where dependent source files should be located.

Example:

```
project/
├── src/
│   ├── HelloWorld.java
│   └── services/
│       └── GreetingService.java
```

**HelloWorld.java**

```
import services.GreetingService;

public class HelloWorld {

    public static void main(String[] args) {
        new GreetingService().greet();
    }
}
```

**services/GreetingService.java**

```
package services;

public class GreetingService {

    public void greet() {
        System.out.println("Hello from Java 25!");
    }
}
```

Execute:

```
java --source-path src src/HelloWorld.java
```

The launcher can locate and compile the dependent source file from the configured source path.

#### 3.3 Source-File Launcher with Multiple Dependencies

Consider an application with multiple source files:

```
project/
├── Main.java
├── service/
│   └── PaymentService.java
└── model/
    └── Payment.java
```

**Main.java**

```
import service.PaymentService;
import model.Payment;

public class Main {

    public static void main(String[] args) {
        Payment payment = new Payment("PAY-1001", 2500);
        new PaymentService().process(payment);
    }
}
```

**model/Payment.java**

```
package model;

public record Payment(String reference, double amount) {}
```

**service/PaymentService.java**

```
package service;

import model.Payment;

public class PaymentService {

    public void process(Payment payment) {
        System.out.println(
            "Processing " + payment.reference()
                + " for " + payment.amount()
        );
    }
}
```

Execute:

```
java --source-path . Main.java
```

The launcher resolves the source dependencies and executes the application.

### 4. How It Works

The Java source-file launcher supports a source-based execution workflow.

When a source file is launched:

1. The launcher identifies the main source file.
2. It compiles the main source file in memory or in its internal execution environment.
3. When a referenced class is required, it attempts to locate the corresponding source file.
4. If the source file is found, it compiles that source file.
5. The resulting class is made available to the running application.

This process is performed automatically by the launcher.

#### Important Behaviour

* The launcher resolves source dependencies when they are required.
* Source files are located using the configured source path.
* Existing compiled class files can also participate in the execution environment.
* The source-file launcher does not replace a conventional Java build system.
* Normal Java compilation and packaging workflows remain unchanged.

### 5. Real-World Use Cases

#### 5.1 Developer Utilities

Small internal utilities often contain a main class and a few supporting classes.

Instead of creating a Maven project for every utility, developers can organize the code into multiple source files and launch it directly.

#### 5.2 Prototyping

Developers can experiment with Java APIs and business logic across multiple source files without first setting up a complete project structure.

#### 5.3 Command-Line Applications

Lightweight command-line applications can be organized into separate classes while retaining simple source-file execution.

#### 5.4 Automation Scripts

Java-based automation scripts can use separate service and utility classes without requiring a manual compilation step.

For example:

```
java --source-path src src/DatabaseMigration.java
```

This can be useful for simple database maintenance and migration utilities.

### 6. Advantages

<table data-header-hidden><thead><tr><th width="201.5"></th><th></th></tr></thead><tbody><tr><td>Advantage</td><td>Description</td></tr><tr><td>Simplified execution</td><td>Dependent Java source files can be compiled automatically.</td></tr><tr><td>Reduced setup</td><td>No separate compilation step for supported source dependencies.</td></tr><tr><td>Better organization</td><td>Small programs can be split across multiple source files.</td></tr><tr><td>Faster prototyping</td><td>Developers can experiment without creating a complete build project.</td></tr><tr><td>Improved scripting</td><td>More practical Java-based command-line utilities.</td></tr></tbody></table>

### 7. Limitations and Considerations

1. **Not a replacement for Maven or Gradle:** Production applications still benefit from dependency management, testing, packaging and reproducible builds.
2. **Source availability:** Required dependent source files must be discoverable through the configured source path or execution environment.
3. **External dependencies:** Third-party libraries still need to be provided through the appropriate classpath or module path.
4. **Package structure:** Source files should follow the expected Java package and directory conventions.
5. **Large applications:** The source-file launcher is intended for lightweight execution scenarios, not as a replacement for enterprise build pipelines.
6. **Execution mode:** Source-file mode and traditional class-file execution have different launcher behaviours and options.

### 8. Compatibility and Migration

<table data-header-hidden><thead><tr><th width="170"></th><th></th></tr></thead><tbody><tr><td>Java Version</td><td>Capability</td></tr><tr><td>Java 11</td><td>Single-file source-code launcher introduced.</td></tr><tr><td>Java 21</td><td>Source-file launcher available, but without JEP 458 multi-file source dependency resolution.</td></tr><tr><td>Java 22</td><td>Multi-file source-code launching introduced.</td></tr><tr><td>Java 23</td><td>Available.</td></tr><tr><td>Java 24</td><td>Available.</td></tr><tr><td>Java 25</td><td>Available as a Final feature.</td></tr></tbody></table>

#### Compiler and Launcher Configuration

No Preview flag is required.

Execute directly:

```
java --source-path src src/Main.java
```

Traditional compilation remains available:

```
javac -d out src/Main.java src/service/PaymentService.java
java -cp out Main
```

#### Migration Recommendation

For existing Maven or Gradle applications, no migration is necessary.

Consider this feature when developing:

* Standalone Java utilities.
* Small automation programs.
* Developer tooling.
* Prototypes and demonstrations.
* Lightweight command-line applications.

### 9. Summary

JEP 458 enhances Java's source-file launcher by allowing applications to use multiple Java source files without manually compiling their dependencies first.

It improves Java's suitability for scripting, prototyping and lightweight command-line applications.

For enterprise backend development, Maven and Gradle remain the recommended build tools. However, this feature makes Java more convenient for developer utilities and standalone programs.

### 10. References

* [JEP 458 – Launch Multi-File Source-Code Programs](https://openjdk.org/jeps/458)
* [Java Launcher Documentation – Java SE 25](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)
* [Java Compiler Documentation – Java SE 25](https://docs.oracle.com/en/java/javase/25/docs/specs/man/javac.html)
* [JEP 330 – Launch Single-File Source-Code Programs](https://openjdk.org/jeps/330)

***

_This feature extends the Java source-file launcher. It does not change the conventional Java compilation, dependency management or application packaging model._
