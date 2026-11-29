# Module Import Declarations

> **JEP:** 511\
> **Introduced:** Java 23 (Preview)\
> **Finalized:** Java 25\
> **Status in Java 25:** Final\
> **Category:** Language Features\
> **Previous JEPs:** JEP 476, JEP 494

### 1. Overview

Module Import Declarations introduce a simplified way to import public types from Java modules using a single import statement.

Before Java 25, developers had to explicitly import individual classes or use package-level wildcard imports. When working with multiple packages exported by the same module, this could result in several import declarations.

Java 25 introduces the following syntax:

```
import module java.base;
```

This imports, on demand, the accessible public top-level classes and interfaces from the packages exported by the specified module and relevant modules that it reads.

The feature simplifies working with modular Java libraries without requiring developers to write multiple package imports.

It is particularly useful when:

* Working with multiple packages from the same Java module.
* Using Java standard library APIs.
* Building modular applications.
* Writing small Java programs and examples.
* Working with APIs that depend on types from other modules.

### 2. Problem Statement

Consider a simple application that uses collections, functional interfaces and streams.

#### Before Java 25

```
import java.util.Map;
import java.util.function.Function;
import java.util.stream.Collectors;
import java.util.stream.Stream;

public class FruitMap {

    public static void main(String[] args) {

        String[] fruits = {"apple", "berry", "citrus"};

        Map<String, String> result = Stream.of(fruits)
                .collect(Collectors.toMap(
                        fruit -> fruit.substring(0, 1),
                        Function.identity()
                ));

        result.forEach((key, value) ->
                System.out.println(key + " " + value));
    }
}
```

The application requires imports from three different packages:

* `java.util`
* `java.util.function`
* `java.util.stream`

All three packages are exported by the `java.base` module.

#### Previous Workaround

Developers could reduce the number of imports by using package-level wildcard imports.

```
import java.util.*;
import java.util.function.*;
import java.util.stream.*;
```

Although this is shorter, it still requires a separate import declaration for each package.

As applications use more packages from the same module, import declarations can become repetitive.

### 3. What's New in Java 25

Java 25 introduces module import declarations, allowing developers to import public types from a module using a single statement.

#### 3.1 Module-Level Import

The new syntax is:

```
import module <module-name>;
```

For example:

```
import module java.base;
```

This makes accessible public top-level classes and interfaces from the exported packages of `java.base` available for use by their simple names.

#### Java 25 Example

The previous example can now be written as:

```
import module java.base;

public class FruitMap {

    public static void main(String[] args) {

        String[] fruits = {"apple", "berry", "citrus"};

        Map<String, String> result = Stream.of(fruits)
                .collect(Collectors.toMap(
                        fruit -> fruit.substring(0, 1),
                        Function.identity()
                ));

        result.forEach((key, value) ->
                System.out.println(key + " " + value));
    }
}
```

The following types are available without individual imports:

* `Map`
* `Function`
* `Collectors`
* `Stream`

This is possible because their packages are exported by `java.base`.

#### 3.2 Import Types from Multiple Packages

A module can export several packages.

Instead of importing each package individually, a module import declaration makes the public top-level types from those exported packages available on demand.

For example:

```
import module java.base;

public class CollectionExample {

    public static void main(String[] args) {

        List<String> names = new ArrayList<>();

        names.add("Java");
        names.add("Spring Boot");
        names.add("Microservices");

        names.forEach(System.out::println);
    }
}
```

Both `List` and `ArrayList` are available through the same module import.

#### 3.3 Import Types from Transitive Module Dependencies

One of the important aspects of this feature is that module imports can also expose types from modules read through the imported module's transitive dependencies.

Consider the `java.sql` module.

It provides JDBC APIs and has transitive dependencies on other modules, including `java.logging` and `java.xml`.

**Java 25:**

```
import module java.sql;

public class DatabaseExample {

    public static void main(String[] args) {

        Connection connection = null;
        Logger logger = Logger.getLogger(
                DatabaseExample.class.getName()
        );

        logger.info("Preparing database connection");
    }
}
```

The import provides access to relevant public types exported by `java.sql` and the modules it reads through transitive dependencies.

This means developers do not need to separately import every relevant package from those transitive modules.

#### 3.4 Combine Module Imports with Traditional Imports

Module import declarations do not replace existing import mechanisms.

They can be used together with:

* Single-type imports.
* Package wildcard imports.
* Static imports.
* Other module import declarations.

Example:

```
import module java.base;
import java.sql.Connection;
import static java.lang.Math.PI;

public class ModuleImportExample {

    public static void main(String[] args) {

        List<String> values = List.of("Java", "25");

        System.out.println(values);
        System.out.println(PI);

        Connection connection = null;
    }
}
```

This provides flexibility when an application needs broad access to one module but only a few specific types from another package.

### 4. How It Works

A module import declaration is processed by the Java compiler as an import-on-demand declaration.

Consider:

```
import module java.base;
```

The compiler makes accessible public top-level classes and interfaces from the following packages available on demand:

1. Packages exported by `java.base` to the current module.
2. Packages exported by modules that the current module reads because of its dependency on `java.base`.

The import declaration does not load every class into memory. It makes the types available for name resolution during compilation.

#### 4.1 Module Readability

A module must be readable by the current module for its module import declaration to be valid.

For example:

```
import module java.sql;
```

In a named module, the current module must read `java.sql`, directly or through the module readability rules.

A corresponding module declaration could be:

```
module com.example.application {
    requires java.sql;
}
```

If the module is not readable, the compiler reports an error.

#### 4.2 Exported Packages

Java modules control which packages are accessible to other modules through `exports` directives.

Consider:

```
module com.example.payment {
    exports com.example.payment.api;

    exports com.example.payment.internal
        to com.example.application;
}
```

A consumer module can access public types from the packages exported to it.

A module import declaration does not bypass module encapsulation.

It cannot expose:

* Non-exported packages.
* Types that are not accessible to the current module.
* Private or package-private types.

#### 4.3 Import on Demand

Module imports use import-on-demand semantics.

This means that importing a module does not immediately import or instantiate every class in that module.

Types are resolved when their simple names are used.

For example:

```
import module java.base;

public class Example {

    public static void main(String[] args) {

        List<String> values = List.of("A", "B");

        System.out.println(values);
    }
}
```

Only the referenced types are relevant to name resolution.

#### 4.4 Handling Ambiguous Type Names

Importing multiple modules can introduce ambiguous simple type names.

For example, both `java.sql` and `java.base` expose a type named `Date`:

```
import module java.base;
import module java.sql;

public class DateExample {

    public static void main(String[] args) {

        java.sql.Date sqlDate =
                java.sql.Date.valueOf("2026-01-01");

        java.util.Date utilDate = new java.util.Date();

        System.out.println(sqlDate);
        System.out.println(utilDate);
    }
}
```

Using the fully qualified class names avoids ambiguity.

Alternatively, use an explicit single-type import when one type should be preferred.

### 5. Real-World Use Cases

#### 5.1 Java Standard Library Usage

Applications that use collections, streams, functional interfaces and other standard Java APIs can reduce repetitive imports.

```
import module java.base;

public class TransactionProcessor {

    public static void main(String[] args) {

        List<String> transactions = List.of(
                "TXN-1001",
                "TXN-1002",
                "TXN-1003"
        );

        transactions.stream()
                .filter(transaction -> transaction.endsWith("1"))
                .forEach(System.out::println);
    }
}
```

#### 5.2 JDBC Applications

Applications that use multiple JDBC-related types can simplify imports.

```
import module java.sql;

public class DatabaseUtility {

    public static void main(String[] args) {

        Connection connection = null;
        PreparedStatement statement = null;
        ResultSet resultSet = null;

        System.out.println("JDBC types are available");
    }
}
```

#### 5.3 Developer Utilities

Small Java utilities often use multiple APIs from the same module.

Module imports can reduce the amount of boilerplate in standalone programs and examples.

#### 5.4 Modular Applications

When working with the Java Platform Module System (JPMS), module imports can make application source files more concise while retaining the module system's access controls.

### 6. Advantages

<table data-header-hidden><thead><tr><th width="265"></th><th></th></tr></thead><tbody><tr><td>Advantage</td><td>Description</td></tr><tr><td>Reduced import declarations</td><td>Import multiple exported packages through one statement.</td></tr><tr><td>Improved readability</td><td>Less repetitive import code.</td></tr><tr><td>Better modular API usage</td><td>Simplifies access to APIs exposed through module dependencies.</td></tr><tr><td>Preserves encapsulation</td><td>Does not bypass module exports or readability rules.</td></tr><tr><td>Backward compatibility</td><td>Existing import declarations continue to work.</td></tr><tr><td>Improved developer experience</td><td>Makes examples and small programs easier to write.</td></tr></tbody></table>

### 7. Limitations and Considerations

1. **No access to non-exported packages:** Module imports respect the module system's encapsulation rules.
2. **Public top-level types only:** The declaration does not import private, package-private or protected types as independent top-level imports.
3. **No static imports:** Static methods and fields still require static import declarations or qualified access.
4. **Potential name ambiguity:** Importing multiple modules can introduce conflicting simple type names.
5. **Module readability required:** The imported module must be readable by the current module.
6. **Does not replace `requires`:** In named modules, module dependencies must still be declared appropriately.
7. **Not always necessary:** If an application uses only one or two types from a module, explicit imports may be clearer.

### 8. Compatibility and Migration

| Java Version | JEP     | Status         |
| ------------ | ------- | -------------- |
| Java 21      | —       | Not available  |
| Java 22      | —       | Not available  |
| Java 23      | JEP 476 | First Preview  |
| Java 24      | JEP 494 | Second Preview |
| Java 25      | JEP 511 | Final          |

#### Compiler Configuration

In Java 23 and Java 24, module import declarations required Preview configuration.

**Java 25:**

```
javac --release 25 ModuleImportExample.java
```

No Preview flag is required.

#### Maven Configuration

```
<properties>
    <maven.compiler.release>25</maven.compiler.release>
</properties>
```

For a named module, ensure the required module dependencies are declared in `module-info.java`.

#### Migration Recommendation

When upgrading from Java 21 to Java 25:

* Review source files that import multiple packages from the same module.
* Consider replacing repetitive imports with module import declarations.
* Retain explicit imports where they improve clarity.
* Check for ambiguous type names when importing multiple modules.
* Ensure module readability and exported-package requirements are satisfied.
* Keep static imports separate.

For existing enterprise applications, adopting this feature is optional. There is no requirement to replace existing import declarations.

### 9. Summary

Module Import Declarations simplify Java imports by allowing developers to import accessible public types from an entire module using one statement.

Instead of importing several packages individually, developers can write:

```
import module java.base;
```

The feature respects Java's module readability and package export rules, so it does not compromise module encapsulation.

For backend developers, this enhancement is most useful in standalone utilities, examples and applications that use multiple packages from the same module.

Java 25 finalizes this feature after two Preview releases.

### 10. References

* [JEP 511 – Module Import Declarations](https://openjdk.org/jeps/511)
* [JEP 494 – Module Import Declarations (Second Preview)](https://openjdk.org/jeps/494)
* [JEP 476 – Module Import Declarations (Preview)](https://openjdk.org/jeps/476)
* [Oracle – Module Import Declarations](https://docs.oracle.com/en/java/javase/25/language/module-import-declarations.html)
* [Java Language Specification – Java SE 25](https://docs.oracle.com/javase/specs/jls/se25/html/index.html)
* [Java Platform Module System](https://openjdk.org/projects/jigsaw/)

***

_Module Import Declarations reduce import boilerplate while preserving Java's module system, accessibility and encapsulation rules._
