# Packaging and Deploying Java Code

### 1. Overview

Java applications typically move through several stages:

1. Writing Java source files.
2. Compiling source code into bytecode.
3. Organizing compiled classes into packages.
4. Packaging classes and resources into JAR files.
5. Resolving dependencies using the classpath or module path.
6. Executing and deploying the application.

Java provides several tools to support these activities.

Important tools include:

| Tool       | Purpose                                |
| ---------- | -------------------------------------- |
| `javac`    | Compiles Java source files             |
| `java`     | Launches Java applications             |
| `jar`      | Creates and manages JAR files          |
| `javadoc`  | Generates API documentation            |
| `jdeps`    | Analyzes dependencies                  |
| `jlink`    | Creates custom runtime images          |
| `jpackage` | Packages applications for distribution |

This domain focuses on understanding how Java code is compiled, packaged, resolved and executed.

***

### 2. Java Compilation and Execution

Java source code is compiled into bytecode, which is executed by the Java Virtual Machine (JVM).

The typical workflow is:

```
Java source files (.java)
        |
        v
     javac
        |
        v
Java bytecode (.class)
        |
        v
      java
        |
        v
       JVM
```

#### 2.1 Compiling a Java Source File

Consider:

```
// HelloWorld.java

public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello Java");
    }
}
```

Compile:

```
javac HelloWorld.java
```

This generates:

```
HelloWorld.class
```

Execute:

```
java HelloWorld
```

Output:

```
Hello Java
```

The `java` launcher expects the class name, not the `.class` filename extension.

Correct:

```
java HelloWorld
```

Incorrect:

```
java HelloWorld.class
```

#### 2.2 Specifying the Output Directory

Use `-d` to specify where compiled class files should be placed.

```
javac -d out HelloWorld.java
```

The compiled class is placed inside the `out` directory.

For a class belonging to a package:

```
package com.example;

public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello");
    }
}
```

Compile:

```
javac -d out HelloWorld.java
```

Output structure:

```
out/
└── com/
    └── example/
        └── HelloWorld.class
```

The directory structure follows the package name.

#### 2.3 Compiling Multiple Source Files

You can compile multiple files together:

```
javac Main.java Service.java Repository.java
```

You can also compile source files using a wildcard:

```
javac src/com/example/*.java
```

A wildcard in the shell generally matches files in that directory, not recursively in every subdirectory.

For more complex source trees, use a source file list or build tool.

#### 2.4 Compiling with Dependencies

Use `-classpath` or `-cp` to specify where the compiler should find required classes and JAR files.

```
javac -cp "lib/*" -d out src/com/example/Main.java
```

The classpath can contain directories and JAR files.

The platform-specific path separator is:

* Linux/macOS: `:`
* Windows: `;`

For example:

```
java -cp "out:lib/*" com.example.Main
```

On Windows:

```
java -cp "out;lib/*" com.example.Main
```

The wildcard `lib/*` includes JAR files directly inside the specified directory. It does not recursively include JAR files in nested directories.

***

### 3. Java Launcher and Source-File Execution

The `java` command can launch applications in different ways.

#### 3.1 Launching a Compiled Class

```
java -cp out com.example.Main
```

The launcher finds the class using the specified classpath and invokes its entry point.

#### 3.2 Launching a JAR

```
java -jar application.jar
```

This launches an executable JAR using its manifest entry point.

#### 3.3 Source-File Mode

Java supports launching a source file directly without explicitly compiling it first.

```
java HelloWorld.java
```

The launcher compiles and executes the source file.

This is useful for small programs and scripts.

Source-file mode is not the same as running a previously compiled class.

#### 3.4 Multi-File Source-Code Launching

Java 22 finalized the ability to launch multi-file source-code programs directly.

For example:

```
src/
├── Main.java
└── Helper.java
```

`Main.java`:

```
public class Main {
    public static void main(String[] args) {
        Helper.printMessage();
    }
}
```

`Helper.java`:

```
public class Helper {
    static void printMessage() {
        System.out.println("Hello from Helper");
    }
}
```

You can launch:

```
java src/Main.java
```

The launcher can locate and compile the supporting source files.

This is useful for simple source-code applications without requiring a separate build step.

For complex applications, conventional compilation and build tools remain preferable.

Refer to the existing Java 25 feature guide for the dedicated explanation of launching multi-file source-code programs.

***

### 4. Packages and Package Structure

Packages organize related Java classes and interfaces.

They help:

* Avoid naming conflicts.
* Organize application code.
* Control package-level access.
* Provide a structured namespace.

#### 4.1 Declaring a Package

```
package com.example.service;

public class UserService {
}
```

The package declaration must appear before imports and type declarations, subject to the Java source-file grammar.

The corresponding directory structure is conventionally:

```
com/
└── example/
    └── service/
        └── UserService.java
```

Java compilers and class loaders use package names to identify classes. The filesystem convention should match the package hierarchy.

#### 4.2 Importing Types

A class can import another type:

```
import java.util.ArrayList;
```

Or import all accessible types declared in a package:

```
import java.util.*;
```

A wildcard import does not recursively import subpackages.

For example:

```
import java.util.*;
```

does not import types from:

```
java.util.concurrent
```

#### 4.3 Fully Qualified Class Names

A fully qualified class name includes the package name.

```
java.util.ArrayList<String> names =
    new java.util.ArrayList<>();
```

This avoids ambiguity when two packages contain types with the same simple name.

#### 4.4 Static Imports

Static imports allow static members to be accessed without qualifying them with their declaring type.

```
import static java.lang.Math.PI;
import static java.lang.Math.sqrt;

public class Example {
    public static void main(String[] args) {
        System.out.println(PI);
        System.out.println(sqrt(25));
    }
}
```

Static wildcard imports are also supported:

```
import static java.lang.Math.*;
```

Static imports do not copy members into the importing class. They only allow unqualified references where resolution permits.

#### 4.5 Package-Level Access

A type or member with no explicit access modifier has package-private access.

It can be accessed by other types in the same package, subject to the normal language access rules.

A package is a namespace and access-control boundary, but it is not the same thing as a module.

***

### 5. Classpath

The classpath tells Java tools where to find ordinary classes and resources.

It can contain:

* Directories containing package structures.
* JAR files.
* Wildcard entries representing JAR files in a directory.

#### 5.1 Setting the Classpath at Runtime

```
java -cp "classes:lib/*" com.example.Main
```

This instructs the launcher to search:

* The `classes` directory.
* JAR files directly inside `lib`.

The `-cp` and `-classpath` options are equivalent.

#### 5.2 Classpath Environment Variable

The `CLASSPATH` environment variable can provide a default classpath.

Example on Linux/macOS:

```
export CLASSPATH=classes:lib/*
```

However, specifying `-cp` or `-classpath` on the command line overrides the environment variable for that launch.

When neither is specified, the default classpath is generally the current directory.

#### 5.3 Classpath and Package Names

Suppose the compiled class is located at:

```
app/
└── com/
    └── example/
        └── Main.class
```

The classpath entry should be:

```
app
```

Launch:

```
java -cp app com.example.Main
```

Do not include the package directory itself as the classpath root when using the fully qualified class name.

#### 5.4 Classpath Limitations

Classpath-based applications do not receive the same strong module boundaries provided by the Java Platform Module System.

Classpath dependencies are generally treated as part of the unnamed module.

This means module-level readability, exports and qualified exports are not enforced in the same way as for named modules.

***

### 6. JAR Files

A JAR (Java Archive) file packages Java classes, resources and metadata into a single archive.

JAR files use the ZIP archive format.

Typical contents:

```
application.jar
├── META-INF/
│   └── MANIFEST.MF
└── com/
    └── example/
        ├── Main.class
        └── UserService.class
```

#### 6.1 Creating a JAR

Assume compiled classes are in the `out` directory.

Create a JAR:

```
jar --create --file application.jar -C out .
```

This packages the contents of `out` into `application.jar`.

Equivalent short-option style:

```
jar cf application.jar -C out .
```

#### 6.2 Listing JAR Contents

```
jar --list --file application.jar
```

Short form:

```
jar tf application.jar
```

#### 6.3 Extracting a JAR

```
jar --extract --file application.jar
```

Short form:

```
jar xf application.jar
```

Extract to a specific directory:

```
jar xf application.jar
```

Run the command from the target extraction directory, or use the appropriate working directory.

#### 6.4 Updating a JAR

```
jar --update --file application.jar -C resources .
```

This adds or replaces entries using the files from the specified directory.

#### 6.5 JAR Files and Classpath

A regular JAR can be added to the classpath:

```
java -cp "application.jar:lib/*" com.example.Main
```

The launcher searches the JAR for the requested class.

***

### 7. Executable JAR Files and Manifest

A JAR becomes executable through a manifest entry identifying the application entry point.

The manifest file is normally located at:

```
META-INF/MANIFEST.MF
```

#### 7.1 Main-Class Attribute

Example manifest:

```
Manifest-Version: 1.0
Main-Class: com.example.Main
```

The `Main-Class` attribute specifies the fully qualified class containing the application's main method.

Create the JAR:

```
jar --create \
    --file application.jar \
    --manifest manifest.mf \
    -C out .
```

Execute:

```
java -jar application.jar
```

#### 7.2 Main-Class Requirements

The entry point class must have a valid launcher-recognized main method.

A traditional main method is:

```
public static void main(String[] args)
```

Java also supports other valid main-method forms under the language and launcher rules. For certification questions, distinguish the traditional entry point from newer compact-source and instance-main capabilities.

A JAR with no usable `Main-Class` entry cannot be launched using `java -jar` as an executable application.

#### 7.3 Class-Path Manifest Attribute

The manifest can specify additional dependencies.

```
Manifest-Version: 1.0
Main-Class: com.example.Main
Class-Path: lib/library-a.jar lib/library-b.jar
```

The entries are space-separated URLs, typically relative to the location of the containing JAR.

This attribute is useful for declaring dependencies for a classpath-based executable JAR.

It is not a substitute for a modular application's module dependency configuration.

#### 7.4 Important Manifest Considerations

* The manifest is stored under `META-INF/MANIFEST.MF`.
* Attribute names are case-insensitive.
* Attribute values follow manifest formatting rules.
* Long lines are folded according to the manifest specification.
* A blank line terminates a manifest section.
* The main section contains attributes applying to the archive as a whole.
* Additional sections can contain metadata for individual archive entries.

***

### 8. Multi-Release JAR Files

A multi-release JAR allows different class implementations to be provided for different Java runtime versions.

It uses version-specific directories:

```
META-INF/versions/
```

Example:

```
application.jar
├── META-INF/
│   ├── MANIFEST.MF
│   └── versions/
│       ├── 11/
│       │   └── com/example/Service.class
│       └── 17/
│           └── com/example/Service.class
└── com/
    └── example/
        └── Service.class
```

The manifest must contain:

```
Multi-Release: true
```

When running on a supporting Java runtime, the runtime can select the highest applicable version-specific implementation.

For example:

* Java 11 can use the Java 11 version.
* Java 17 can use the Java 17 version.
* A newer runtime can use the highest applicable versioned implementation, falling back to the root implementation when necessary.

This allows libraries to use newer platform capabilities while retaining compatibility with older Java releases.

***

### 9. Java Platform Module System

The Java Platform Module System (JPMS) was introduced in Java 9.

It provides a stronger way to organize applications and libraries than packages and classpath alone.

A module is a named collection of packages and resources with an explicit declaration of:

* Its name.
* Required modules.
* Packages it exports.
* Services it uses or provides.
* Other module-level metadata.

#### 9.1 Module Descriptor

A module is described using:

```
module-info.java
```

Example:

```
module com.example.app {
    requires java.logging;
    exports com.example.api;
}
```

This declares:

* Module name: `com.example.app`.
* Dependency on `java.logging`.
* Publicly accessible API package: `com.example.api`.

The module descriptor is compiled into:

```
module-info.class
```

#### 9.2 Module Directory Structure

```
src/
└── com.example.app/
    ├── module-info.java
    └── com/
        └── example/
            └── app/
                └── Main.java
```

Compile:

```
javac -d out --module-source-path src \
    -m com.example.app
```

The output is organized by module.

#### 9.3 `requires`

The `requires` directive declares a dependency on another module.

```
module com.example.app {
    requires java.logging;
}
```

A module must read the modules it depends on.

A dependency on another named module is declared through `requires`.

Important variations:

```
requires transitive some.module;
```

A transitive dependency makes the required module readable to modules that read the declaring module.

```
requires static some.module;
```

A static dependency is required at compile time but is optional at runtime in the relevant module-resolution context.

#### 9.4 `exports`

The `exports` directive makes a package accessible to other modules that read the exporting module.

```
module com.example.library {
    exports com.example.api;
}
```

Only exported packages become part of the module's accessible API through ordinary module access rules.

A module does not automatically export every package.

Qualified export:

```
module com.example.library {
    exports com.example.internal to com.example.app;
}
```

This exports the package only to the named target module.

#### 9.5 `opens`

The `opens` directive allows deep reflective access to types in a package.

```
module com.example.library {
    opens com.example.model;
}
```

Qualified open:

```
module com.example.library {
    opens com.example.model to some.framework;
}
```

Difference:

| Directive | Purpose                                                    |
| --------- | ---------------------------------------------------------- |
| `exports` | Makes public types accessible through normal module access |
| `opens`   | Allows deep reflection on types in the package             |

Opening a package does not make its types generally accessible through ordinary source-level imports.

#### 9.6 `open module`

An open module allows deep reflective access to all its packages.

```
open module com.example.app {
    requires java.sql;
}
```

An open module cannot also declare individual `opens` directives in its descriptor.

It can still declare `exports` directives.

#### 9.7 `uses` and `provides`

JPMS supports service-provider mechanisms through the module descriptor.

A module that consumes a service declares:

```
module com.example.app {
    uses com.example.spi.PaymentProcessor;
}
```

A provider module declares:

```
module com.example.provider {
    provides com.example.spi.PaymentProcessor
        with com.example.provider.CardProcessor;
}
```

The service type and provider implementation must satisfy the service-provider requirements.

At runtime, consumers can discover implementations using:

```
ServiceLoader<PaymentProcessor> loader =
    ServiceLoader.load(PaymentProcessor.class);
```

This supports decoupled implementations and plugin-style architectures.

#### 9.8 Module Descriptor Directives Summary

| Directive             | Purpose                                                                |
| --------------------- | ---------------------------------------------------------------------- |
| `requires`            | Declares a dependency                                                  |
| `requires transitive` | Makes a dependency readable to downstream modules                      |
| `requires static`     | Declares an optional runtime dependency with compile-time requirements |
| `exports`             | Exposes a package                                                      |
| `opens`               | Enables reflective access to a package                                 |
| `uses`                | Declares a consumed service                                            |
| `provides ... with`   | Declares a service implementation                                      |

***

### 10. Compiling and Running Modular Applications

#### 10.1 Compiling a Module

Example structure:

```
src/
└── com.example.app/
    ├── module-info.java
    └── com/example/app/Main.java
```

Compile:

```
javac -d mods --module-source-path src \
    -m com.example.app
```

The compiled module is placed under:

```
mods/
└── com.example.app/
```

#### 10.2 Running a Module

Use `--module-path` or `-p` to identify modules.

```
java --module-path mods \
    --module com.example.app
```

Short form:

```
java -p mods -m com.example.app
```

The module launcher resolves the module and invokes its entry point.

#### 10.3 Module Path vs Classpath

| Feature              | Classpath                            | Module path                  |
| -------------------- | ------------------------------------ | ---------------------------- |
| Main purpose         | Locates classes and JARs             | Locates modules              |
| Module identity      | Usually unnamed module               | Named modules                |
| Dependencies         | Classpath visibility                 | Explicit module dependencies |
| Package exports      | Not enforced as named-module exports | Enforced                     |
| Strong encapsulation | Limited                              | Supported                    |
| Module descriptor    | Not required                         | Used for explicit modules    |

A modular JAR can be placed on the module path.

A JAR without an explicit module descriptor can sometimes be treated as an automatic module on the module path.

#### 10.4 Automatic Modules

An automatic module is created when a non-modular JAR is placed on the module path.

Its module name may be derived from the JAR filename or an `Automatic-Module-Name` manifest attribute.

Automatic modules:

* Read all other modules resolved in the configuration.
* Export all their packages.
* Do not provide the same encapsulation guarantees as explicit modules.

They are useful for migration from classpath-based libraries to JPMS.

#### 10.5 Unnamed Module

Classes and JARs loaded from the classpath belong to the unnamed module associated with their class loader.

The unnamed module:

* Does not have an explicit module descriptor.
* Reads all modules in the relevant configuration.
* Exports all its packages for module-access purposes.

This allows traditional classpath applications to coexist with modular Java applications.

***

### 11. Modular JAR Files

A modular JAR contains a module descriptor.

The descriptor is stored as:

```
module-info.class
```

It is normally located at the root of the JAR.

Example:

```
application.jar
├── META-INF/
│   └── MANIFEST.MF
├── module-info.class
└── com/
    └── example/
        └── Main.class
```

Create a modular JAR from compiled module output:

```
jar --create \
    --file application.jar \
    -C mods/com.example.app .
```

Inspect its module descriptor:

```
jar --describe-module --file application.jar
```

The `jar` tool can also create and manage modular JARs using module-related options.

***

### 12. Module Resolution and Dependency Analysis

The Java tools provide ways to inspect module dependencies and diagnose packaging problems.

#### 12.1 `--module-path`

Specifies where the launcher or compiler should locate modules.

```
java --module-path mods:lib \
    --module com.example.app
```

#### 12.2 `--add-modules`

Adds specified modules to the root set of modules for resolution.

```
java --add-modules java.sql \
    --module-path mods \
    --module com.example.app
```

#### 12.3 `--add-reads`

Adds a readability relationship between modules.

This is mainly useful for migration and troubleshooting.

#### 12.4 `--add-exports`

Allows access to a package that is not normally exported to the target module.

Example:

```
java --add-exports source.module/package.name=target.module \
    --module-path mods \
    --module target.module
```

#### 12.5 `--add-opens`

Allows deep reflective access to a package.

This is often useful when a framework or library needs reflective access to non-public members.

These command-line options should generally be treated as migration or compatibility mechanisms rather than replacements for correct module descriptors.

#### 12.6 `jdeps`

The `jdeps` tool analyzes dependencies of Java class files and JARs.

Example:

```
jdeps application.jar
```

It can help identify:

* Dependencies on other packages.
* Dependencies on platform modules.
* Internal JDK API usage.
* Potential module migration requirements.

For module dependency analysis:

```
jdeps --list-deps application.jar
```

The tool is particularly useful when migrating classpath-based applications to JPMS.

***

### 13. Creating Custom Runtime Images with `jlink`

`jlink` creates a custom runtime image containing selected modules and their dependencies.

It is useful when an application needs a smaller, tailored Java runtime rather than a complete standard JDK installation.

Example:

```
jlink \
    --module-path "$JAVA_HOME/jmods:mods" \
    --add-modules com.example.app \
    --output custom-runtime
```

This creates a runtime image containing the requested module and its resolved dependencies.

#### 13.1 Important `jlink` Options

| Option              | Purpose                                      |
| ------------------- | -------------------------------------------- |
| `--module-path`     | Specifies module locations                   |
| `--add-modules`     | Selects root modules                         |
| `--output`          | Specifies the output runtime directory       |
| `--strip-debug`     | Removes debug information                    |
| `--compress`        | Controls compression of resources            |
| `--no-header-files` | Excludes C header files                      |
| `--no-man-pages`    | Excludes manual pages                        |
| `--launcher`        | Creates an application launcher in the image |

#### 13.2 Runtime Image vs JAR

A JAR packages application classes and resources.

A custom runtime image packages the Java runtime components required by the selected modules.

They solve different problems.

A JAR does not automatically contain a complete Java runtime.

***

### 14. Packaging Applications with `jpackage`

`jpackage` creates installable application packages for supported platforms.

Depending on the platform, it can produce formats such as:

* Windows application packages.
* macOS application packages.
* Linux application packages.

It can package an application together with a runtime image.

Example:

```
jpackage \
    --name MyApplication \
    --input input \
    --main-jar application.jar \
    --main-class com.example.Main
```

For modular applications, module-related options can be used instead of the main JAR options.

Important options include:

| Option            | Purpose                                      |
| ----------------- | -------------------------------------------- |
| `--name`          | Application name                             |
| `--input`         | Directory containing application input files |
| `--main-jar`      | Main JAR file                                |
| `--main-class`    | Main class                                   |
| `--module`        | Main module and optionally its main class    |
| `--runtime-image` | Runtime image to include                     |
| `--dest`          | Output directory                             |
| `--type`          | Installer/package type where supported       |

`jpackage` is intended for application distribution, not merely class compilation.

***

### 15. Other Java Development and Packaging Tools

#### 15.1 `javadoc`

Generates API documentation from Java source code and documentation comments.

Example:

```
javadoc -d docs src/com/example/*.java
```

It processes documentation comments and produces HTML documentation.

Java 25 also includes Markdown documentation comment support, which is covered in the existing Java 25 feature guide.

#### 15.2 `javap`

The `javap` tool disassembles class files and displays information about compiled classes.

Example:

```
javap -c HelloWorld
```

The `-c` option displays bytecode instructions.

Other useful options include:

* `-p`: Shows all classes and members, including private members.
* `-v`: Displays detailed class-file information.
* `-s`: Displays internal type signatures.

#### 15.3 `jar --describe-module`

Displays module information for a modular JAR or related archive.

```
jar --describe-module --file application.jar
```

#### 15.4 Build Tools

Real-world Java projects commonly use build tools such as Maven and Gradle.

They automate:

* Dependency resolution.
* Compilation.
* Test execution.
* Packaging.
* Resource processing.
* Plugin execution.
* Build lifecycle management.

The Java certification focus is primarily on the underlying Java compilation, packaging and module concepts rather than detailed Maven or Gradle plugin configuration.

***

### 16. Java 25 Packaging and Deployment Considerations

Java 25 does not replace the fundamental compilation, classpath, JAR and module mechanisms.

The important approach is to understand the existing Java platform tools and recognize newer Java language and launcher capabilities where relevant.

Relevant Java 25 connections include:

* Multi-file source-code launching, finalized in Java 22.
* Compact source files and instance main methods, finalized in Java 25.
* Module import declarations, finalized in Java 25.
* Markdown documentation comments, finalized in Java 23.
* Class-File API, finalized in Java 24.

These features can affect how applications are written, launched, documented or inspected, but they do not eliminate the standard packaging model.

Refer to the existing Java 25 feature guide for dedicated explanations of these features.

***

### 17. Common Certification Traps

1. **Compilation vs execution:** `javac` compiles source code; `java` launches applications.
2. **Class name vs filename:** Launch a compiled class using its fully qualified class name, without `.class`.
3. **Package structure:** The classpath root is the directory above the package hierarchy.
4. **Classpath wildcard:** `lib/*` includes JARs directly inside `lib`, not nested directories.
5. **Classpath override:** An explicit `-cp` or `-classpath` overrides the `CLASSPATH` environment variable.
6. **Wildcard imports:** `import java.util.*` does not import `java.util.concurrent`.
7. **Static imports:** Static imports provide unqualified access; they do not copy members.
8. **JAR structure:** A JAR is a ZIP-based archive containing classes, resources and metadata.
9. **Executable JAR:** `java -jar` relies on a valid application entry point, normally specified by `Main-Class`.
10. **Manifest classpath:** The manifest `Class-Path` attribute declares additional classpath dependencies; it does not replace module dependencies.
11. **Manifest location:** The main manifest is stored at `META-INF/MANIFEST.MF`.
12. **Multi-release JAR:** The manifest must declare `Multi-Release: true` for versioned entries to be treated as a multi-release JAR.
13. **Module descriptor:** An explicit named module uses `module-info.class`.
14. **`requires`:** Declares module dependencies; it does not export packages.
15. **`exports`:** Makes public package types accessible through normal module access.
16. **`opens`:** Enables deep reflection; it does not provide ordinary source-level access.
17. **`requires transitive`:** Propagates readability to modules that read the declaring module.
18. **`requires static`:** Represents a compile-time dependency that can be optional at runtime.
19. **Automatic modules:** A non-modular JAR on the module path can become an automatic module.
20. **Unnamed module:** Classpath content belongs to an unnamed module.
21. **Module path vs classpath:** They are not interchangeable; named modules have explicit dependency and encapsulation rules.
22. **`jlink`:** Creates custom runtime images from modules; it does not simply create an executable JAR.
23. **`jpackage`:** Creates distributable application packages.
24. **`jdeps`:** Analyzes dependencies; it does not compile or package applications.
25. **`javap`:** Inspects compiled class files and bytecode; it does not execute them.
26. **Source-file mode:** `java Main.java` launches source code; it is not the same as `java Main`.
27. **Module exports and reflection:** A package being exported does not automatically mean deep reflection into its private members is allowed.
28. **Module services:** `uses` declares a service dependency; `provides ... with` declares a provider.

***

### 18. Practical Development Considerations

When packaging Java applications:

* Keep package names consistent with the source directory structure.
* Use explicit classpath configuration for traditional applications.
* Prefer reproducible builds through Maven or Gradle.
* Keep application dependencies separate from JDK-provided modules.
* Use executable JARs when a simple classpath-based deployment is sufficient.
* Use JPMS when explicit module boundaries and dependency declarations provide value.
* Use `jdeps` when assessing module dependencies or internal JDK API usage.
* Use `jlink` when a custom runtime image is appropriate.
* Use `jpackage` when distributing platform-specific application installers.
* Avoid relying on undocumented JDK internals.
* Verify that the target runtime version supports the bytecode and APIs used by the application.

For backend services, the deployment artifact is commonly a JAR or container image. The Java packaging concepts remain important even when Docker, Kubernetes or an application platform handles the final deployment.

***

### 19. Official References

* [Java 25 Documentation](https://docs.oracle.com/en/java/javase/25/)
* [Java Launcher](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)
* [Java Compiler (`javac`)](https://docs.oracle.com/en/java/javase/25/docs/specs/man/javac.html)
* [JAR Tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jar.html)
* [Java Platform Module System](https://docs.oracle.com/en/java/javase/25/docs/specs/man/module-summary.html)
* [Java Module System Specification](https://docs.oracle.com/javase/specs/jls/se25/html/jls-7.html)
* [jlink Tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jlink.html)
* [jpackage Tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jpackage.html)
* [jdeps Tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jdeps.html)
* [javadoc Tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/javadoc.html)
* [javap Tool](https://docs.oracle.com/en/java/javase/25/docs/specs/man/javap.html)

***

### 20. Study Checklist

* Explain the Java compilation and execution lifecycle.
* Compile Java source files using `javac`.
* Understand the purpose of `-d`, `-cp` and `-classpath`.
* Execute compiled classes using the `java` launcher.
* Understand source-file execution mode.
* Understand package declarations, imports and fully qualified names.
* Explain classpath roots and wildcard behavior.
* Create, list, extract and update JAR files.
* Understand executable JARs and manifest attributes.
* Explain multi-release JAR behavior.
* Understand module descriptors and module structure.
* Distinguish `requires`, `exports`, `opens`, `uses` and `provides`.
* Understand automatic and unnamed modules.
* Compile and launch modular applications.
* Distinguish classpath from module path.
* Understand module resolution and dependency analysis.
* Explain the purpose of `jdeps`, `jlink` and `jpackage`.
* Recognize the purpose of `javadoc` and `javap`.
* Identify common compilation, packaging and deployment errors.

**Completion objective:** Be able to interpret Java compiler and launcher commands, understand where classes and modules are resolved from, identify JAR manifest behavior, and determine how a Java application is packaged and launched.
