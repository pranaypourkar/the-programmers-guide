# Class-File API

**JEP:** 484\
**Status:** Final\
**Introduced:** Java 22 (Preview)\
**Finalized:** Java 24\
**Available in:** Java 24 and later, including Java 25\
**Package:** `java.lang.classfile`

**Evolution history:**

| Java Version | JEP     | Status         |
| ------------ | ------- | -------------- |
| Java 22      | JEP 457 | First Preview  |
| Java 23      | JEP 466 | Second Preview |
| Java 24      | JEP 484 | Final          |
| Java 25      | —       | Standard API   |

***

### 1. Overview

The Class-File API provides a standard Java API for reading, generating, and transforming Java class files (`.class` files).

A Java class file contains the bytecode and metadata required by the JVM to load and execute a class.

It includes information such as:

* Class and superclass definitions.
* Implemented interfaces.
* Fields and methods.
* Method bytecode instructions.
* Access modifiers and flags.
* Annotations and attributes.
* Constant pool entries.
* Stack maps and debugging information.

Historically, Java frameworks and tools that needed to inspect or modify bytecode relied on third-party libraries such as ASM, Javassist, or BCEL.

The JDK also contained internal class-file processing implementations, but these were not intended as public APIs.

JEP 484 introduces a supported, standard API that allows developers to perform these operations directly through the JDK.

The API supports three primary operations:

1. **Parsing:** Read an existing class file and inspect its structure.
2. **Generation:** Create a new class file programmatically.
3. **Transformation:** Modify an existing class file and generate a new version.

It is particularly relevant to framework developers, bytecode instrumentation tools, application servers, build tools, profilers, and libraries that work with Java classes at runtime or during compilation.

### 2. Problem Statement

Java frameworks frequently need to inspect or modify classes to implement advanced functionality.

Examples include:

* Spring dependency injection and bean processing.
* Hibernate entity enhancement.
* Runtime proxy generation.
* Code coverage instrumentation.
* Application performance monitoring.
* Mocking frameworks.
* Profiling and debugging tools.
* Ahead-of-time code generation.

Consider a Java class:

```
public class PaymentService {

    public void processPayment() {
        System.out.println("Processing payment");
    }
}
```

At runtime, the JVM works with the compiled class file rather than the original Java source code.

A framework that wants to inspect or modify the `processPayment()` method must understand the class-file structure and bytecode instructions.

Before Java 24, developers generally relied on external libraries or internal JDK implementations for this work.

This created several challenges:

* **External dependencies:** Frameworks needed to maintain dependencies on bytecode-processing libraries.
* **JDK compatibility:** Class-file formats evolve as Java introduces new language and JVM features.
* **Internal API dependency:** Some tools relied on unsupported JDK internals.
* **Maintenance overhead:** Bytecode libraries needed updates to understand newer class-file structures.
* **Implementation complexity:** Developers had to work with low-level class-file structures and instruction formats.

The Class-File API addresses these challenges by providing a supported API that evolves alongside the JDK.

### 3. What's New in Java 24

#### 3.1 Standard Class-File Processing API

Java introduces the `java.lang.classfile` package, along with related packages:

| Package                            | Responsibility                                   |
| ---------------------------------- | ------------------------------------------------ |
| `java.lang.classfile`              | Main parsing, generation, and transformation API |
| `java.lang.classfile.attribute`    | Class-file attributes                            |
| `java.lang.classfile.constantpool` | Constant pool structures                         |
| `java.lang.classfile.instruction`  | Bytecode instruction representations             |

The API follows the structure defined by the JVM Specification.

The main entry point is the `ClassFile` interface.

```
import java.lang.classfile.ClassFile;

ClassFile classFile = ClassFile.of();
```

`ClassFile.of()` creates a Class-File API context with default options.

The context is used to parse, generate, transform, and verify class files.

#### 3.2 Parsing Class Files

The API provides `ClassFile.parse()` to read an existing class file.

Example:

```
import java.lang.classfile.ClassFile;
import java.lang.classfile.ClassModel;

import java.nio.file.Path;

public class ClassFileReader {

    public static void main(String[] args) throws Exception {

        ClassFile classFile = ClassFile.of();

        ClassModel model = classFile.parse(
            Path.of("PaymentService.class")
        );

        System.out.println(
            "Class: " + model.thisClass().name()
        );

        System.out.println(
            "Methods: " + model.methods().size()
        );

        model.methods().forEach(method ->
            System.out.println(
                method.methodName().stringValue()
            )
        );
    }
}
```

The `ClassModel` represents an immutable description of the parsed class file.

It provides access to:

* Class metadata.
* Fields.
* Methods.
* Attributes.
* Constant pool information.
* Method code and instructions.

The API also supports parsing class files from byte arrays:

```
byte[] bytes = Files.readAllBytes(
    Path.of("PaymentService.class")
);

ClassModel model = ClassFile.of().parse(bytes);
```

Parsing is designed to be lazy. The API can avoid processing parts of the class file that are not needed by the caller.

This is useful when scanning large numbers of class files but only inspecting selected metadata.

#### 3.3 Generating Class Files

The API supports generating class files programmatically through builders.

The main building abstractions include:

* `ClassBuilder`
* `FieldBuilder`
* `MethodBuilder`
* `CodeBuilder`

Each builder provides methods for adding the corresponding class-file elements.

The following example demonstrates the basic structure of generating a class:

```
import java.lang.classfile.ClassFile;
import java.lang.constant.ClassDesc;

public class ClassFileGenerator {

    public static void main(String[] args) throws Exception {

        ClassDesc classDesc = ClassDesc.of("GeneratedService");

        byte[] classBytes = ClassFile.of().build(
            classDesc,
            classBuilder -> classBuilder
                .withFlags(ClassFile.ACC_PUBLIC)
        );

        Files.write(
            Path.of("GeneratedService.class"),
            classBytes
        );
    }
}
```

This demonstrates the basic generation mechanism. It creates a class file with the specified class name and public access flag; it does not add application methods or constructors.

For more complex class generation, builders can add:

* Fields.
* Constructors.
* Methods.
* Method bodies.
* Bytecode instructions.
* Attributes.

The API handles class-file structures such as the constant pool and instruction representation.

#### 3.4 Transforming Existing Class Files

Transformation is one of the most important capabilities of the API.

A transformation reads an existing class file, applies selected changes, and produces a new class file.

For example, a transformation can:

* Remove methods.
* Add methods.
* Modify method bodies.
* Replace bytecode instructions.
* Change class metadata.
* Modify fields or attributes.

The API provides transformation interfaces at different levels:

| Transformation    | Responsibility                   |
| ----------------- | -------------------------------- |
| `ClassTransform`  | Transforms class-level elements  |
| `FieldTransform`  | Transforms field-level elements  |
| `MethodTransform` | Transforms method-level elements |
| `CodeTransform`   | Transforms bytecode instructions |

Example: Remove methods whose names start with `debug`.

```
import java.lang.classfile.ClassFile;
import java.lang.classfile.ClassModel;
import java.lang.classfile.ClassTransform;
import java.lang.classfile.MethodModel;

public class ClassFileTransformer {

    public static void main(String[] args) throws Exception {

        ClassFile classFile = ClassFile.of();

        ClassModel model = classFile.parse(
            Path.of("PaymentService.class")
        );

        ClassTransform transform = ClassTransform.dropping(
            element -> element instanceof MethodModel method
                && method.methodName()
                    .stringValue()
                    .startsWith("debug")
        );

        byte[] transformedBytes =
            classFile.transformClass(model, transform);

        Files.write(
            Path.of("PaymentService.class"),
            transformedBytes
        );
    }
}
```

The transformation removes matching method elements while preserving other class elements.

This example overwrites the original class file. In a real build or instrumentation pipeline, write the transformed output to a separate location and validate it before replacing the original artifact.

#### 3.5 Bytecode Instruction Transformation

The API can also transform individual bytecode instructions.

For example, a framework may need to intercept method invocations or inject additional instructions into selected methods.

The `CodeTransform` interface provides access to individual code elements.

Conceptual example:

```
CodeTransform transform = (builder, element) -> {

    if (element instanceof InvokeInstruction instruction) {

        // Inspect the invocation and optionally
        // replace it with another instruction.

    } else {

        builder.with(element);
    }
};
```

The builder receives the transformed elements.

An implementation can:

* Preserve an instruction using `builder.with(element)`.
* Drop an instruction by not forwarding it.
* Replace an instruction by emitting a different instruction.
* Emit multiple instructions for one original instruction.

This is useful for bytecode instrumentation and method interception.

The transformation can then be applied to method bodies or lifted to a class-level transformation.

#### 3.6 Class-File Verification

The API provides verification support through `ClassFile.verify()`.

Example:

```
import java.lang.classfile.ClassFile;

import java.nio.file.Path;

public class ClassFileVerification {

    public static void main(String[] args) throws Exception {

        ClassFile classFile = ClassFile.of();

        var errors = classFile.verify(
            Path.of("PaymentService.class")
        );

        if (errors.isEmpty()) {
            System.out.println("Class file verification passed");
        } else {
            errors.forEach(System.out::println);
        }
    }
}
```

Verification returns a list of `VerifyError` instances.

An empty list indicates that no verification errors were found by the API.

This is useful when generating or transforming class files programmatically.

However, verification does not prove that the application behaves correctly or that every runtime linkage and deployment requirement will be satisfied.

### 4. How It Works

#### 4.1 Core Architecture

The Class-File API is built around three primary concepts:

1. Elements
2. Builders
3. Transforms

```
                Class-File API
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Elements     Builders     Transforms
          |            |            |
          v            v            v
     Read Class    Generate      Modify
     Structure     Class Files   Class Files
          |            |            |
          +------------+------------+
                       |
                       v
                  .class File
```

#### 4.2 Elements

Elements are immutable representations of class-file components.

Examples include:

* `ClassElement`
* `FieldElement`
* `MethodElement`
* `CodeElement`

A class file is represented as a hierarchy of elements.

For example:

```
ClassModel
   |
   +-- ClassElement
   |
   +-- FieldModel
   |
   +-- MethodModel
          |
          +-- MethodElement
          |
          +-- CodeModel
                 |
                 +-- CodeElement
                        |
                        +-- Instructions
```

This structure allows developers to navigate class-file contents without manually decoding the binary format.

#### 4.3 Models

Models provide immutable views of parsed class-file structures.

Important model types include:

| Model         | Represents                     |
| ------------- | ------------------------------ |
| `ClassModel`  | Complete class file            |
| `FieldModel`  | A field                        |
| `MethodModel` | A method                       |
| `CodeModel`   | Method bytecode                |
| `RecordModel` | Record-related class structure |

A model provides access to its contained elements and metadata.

For example:

```
ClassModel model = ClassFile.of().parse(bytes);

model.fields().forEach(field ->
    System.out.println(field.fieldName().stringValue())
);

model.methods().forEach(method ->
    System.out.println(method.methodName().stringValue())
);
```

Models are immutable. Changes are performed by creating a new class file through builders or transformations.

#### 4.4 Builders

Builders are responsible for constructing class-file elements.

The API provides a builder for each major structure.

For example:

```
ClassBuilder
    |
    +-- withField()
    |
    +-- withMethod()
           |
           +-- MethodBuilder
                  |
                  +-- withCode()
                         |
                         +-- CodeBuilder
                                |
                                +-- Bytecode Instructions
```

Builders allow developers to construct a class file without manually assembling its binary representation.

#### 4.5 Transforms

Transforms represent operations that modify class-file elements.

A transform receives an element and a builder.

It can:

* Preserve the element.
* Remove it.
* Replace it.
* Generate additional elements.

Transformations can be composed using `andThen()`.

This makes it possible to build reusable transformation pipelines.

For example, one transformation can modify method bodies while another updates class metadata.

#### 4.6 Lazy Parsing

The Class-File API is designed to process class-file structures lazily.

It does not necessarily need to fully process every method body or attribute when a caller only needs class metadata.

For example, a framework scanning a large collection of class files might only need to identify classes annotated with a particular annotation.

It can inspect the relevant metadata without necessarily processing every bytecode instruction.

This can reduce unnecessary parsing work, depending on the operation and processing options.

### 5. Practical Use Cases

#### 5.1 Bytecode Instrumentation

Monitoring and observability tools often need to inject additional logic into application methods.

For example, an instrumentation tool might add timing logic around selected method calls.

Conceptually:

```
Original Method
      |
      v
Class-File API
      |
      v
Inject Instrumentation
      |
      v
Transformed Method
      |
      v
Runtime Execution
```

Possible applications include:

* Method execution timing.
* Tracing instrumentation.
* Method invocation counting.
* Profiling.
* Runtime diagnostics.

The Class-File API provides the building blocks for such instrumentation.

#### 5.2 Framework Development

Frameworks often inspect classes and annotations to discover application components.

For example, a framework may scan classes to identify:

* Dependency injection components.
* Entity classes.
* Configuration classes.
* Interceptors.
* Custom annotations.

The Class-File API provides a standard way to inspect class metadata.

It can be useful in build-time processing, framework tooling, and class-file analysis.

It does not automatically replace reflection or framework-specific scanning mechanisms.

#### 5.3 Runtime Proxy and Class Generation

Libraries that generate classes dynamically can use the API to construct class files.

Potential use cases include:

* Proxy classes.
* Adapter implementations.
* Runtime-generated accessors.
* Specialized method implementations.
* Framework-generated helper classes.

The generated class can then be defined through an appropriate class loader or another supported class-definition mechanism.

Class generation and class loading are separate concerns: the Class-File API generates the bytes but does not automatically define or execute the class.

#### 5.4 Build-Time Bytecode Transformation

Build tools can inspect and transform class files before packaging an application.

Examples include:

* Removing debug-only methods.
* Adding instrumentation.
* Modifying selected method bodies.
* Inspecting class-file metadata.
* Generating additional classes.

This can be useful in custom build plugins and application packaging pipelines.

#### 5.5 Static Analysis and Code Inspection

The API can be used to inspect compiled classes without relying on Java source files.

Possible use cases include:

* Finding classes with specific annotations.
* Inspecting method signatures.
* Checking class-file versions.
* Detecting particular bytecode instructions.
* Building custom class-file analysis tools.

This is useful when source code is unavailable but compiled class files are accessible.

#### 5.6 Spring and Backend Framework Ecosystem

For backend engineers, the API is relevant primarily at the framework and infrastructure level.

A simplified architecture could look like:

```
Spring Boot Application
          |
          v
Framework / Instrumentation Library
          |
          v
Class-File API
          |
          v
Inspect or Transform Class Files
          |
          v
Generated / Transformed Bytecode
```

Potential applications include custom instrumentation agents, framework extensions, bytecode analysis utilities, and build-time enhancement tools.

Most Spring Boot application developers will not need to use this API directly.

Existing framework features such as dependency injection, AOP, proxies, and monitoring should continue to be used through their supported framework abstractions.

### 6. Advantages

* **Standard JDK API:** Provides supported class-file processing functionality without requiring a separate bytecode library for every use case.
* **JDK evolution:** The API evolves alongside the Java platform and its class-file format.
* **Structured representation:** Class files are exposed through models and immutable elements.
* **Programmatic generation:** New class files can be created using builders.
* **Flexible transformations:** Classes, fields, methods, and bytecode instructions can be transformed.
* **Composable operations:** Transformation logic can be reused and combined.
* **Lazy processing:** Unnecessary class-file structures can be skipped when they are not needed.
* **Verification support:** Generated and transformed class files can be checked using the API.

### 7. Limitations and Considerations

#### 7.1 Advanced API

The Class-File API is intended primarily for developers building frameworks, libraries, and bytecode-processing tools.

It requires knowledge of:

* JVM class-file structure.
* Bytecode instructions.
* Method descriptors.
* Constant pool entries.
* Class loading.
* Stack maps and verification.
* JVM execution semantics.

It is not typically required for ordinary business application development.

#### 7.2 Not a Java Source-Code API

The Class-File API operates on compiled class files.

It does not parse or transform Java source code.

For source-code analysis and transformation, use compiler APIs or dedicated source-processing tools.

#### 7.3 Transformation Correctness

Modifying bytecode incorrectly can result in:

* `VerifyError`.
* `ClassFormatError`.
* Linkage errors.
* Runtime exceptions.
* Incorrect application behaviour.

Developers must ensure that the generated bytecode and metadata remain valid.

#### 7.4 Stack Maps and Class Hierarchy Resolution

Some transformations affect method control flow and therefore require valid stack-map information.

The API provides mechanisms for class hierarchy resolution and stack-map generation.

When generating or transforming bytecode that changes control flow, ensure that the required hierarchy information is available.

Do not assume every transformation can safely preserve all existing attributes.

#### 7.5 Custom Attributes

Some frameworks and tools use custom class-file attributes.

The API supports custom attribute mapping, but custom attributes require appropriate handling during parsing and transformation.

Unknown or unrecognized attributes may not always be safely retained when a transformation changes the class-file structures on which they depend.

#### 7.6 Not an Automatic Replacement for ASM

The Class-File API provides a standard alternative for class-file processing, but existing ASM-based libraries do not need to be replaced automatically.

Migration should consider:

* Existing framework dependencies.
* Supported Java versions.
* Required transformation capabilities.
* Performance.
* Third-party library compatibility.
* Custom attribute handling.

#### 7.7 Class Loading Is Separate

Generating class bytes does not automatically make a class available to the JVM.

The application still needs an appropriate class-loading mechanism.

For example, a generated class may be defined using a class loader or another supported mechanism, subject to package, module, and access restrictions.

### 8. Compatibility and Migration

#### 8.1 Java Version Compatibility

| Java Version | Availability                         |
| ------------ | ------------------------------------ |
| Java 21      | Not available                        |
| Java 22      | Preview — JEP 457                    |
| Java 23      | Second Preview — JEP 466             |
| Java 24      | Final — JEP 484                      |
| Java 25      | Final API, no preview flags required |

The API is part of `java.base`, so no additional module dependency is required for ordinary classpath applications.

#### 8.2 Maven Configuration

For Java 25 projects:

```
<properties>
    <maven.compiler.release>25</maven.compiler.release>
</properties>
```

No external Maven dependency is required.

No preview flags are required when using the finalized Java 24 API in Java 25.

#### 8.3 Migration from Third-Party Libraries

Applications using ASM, Javassist, or BCEL do not need to migrate immediately.

A migration assessment should consider:

1. Identify existing class-file processing use cases.
2. Review the required parsing and transformation operations.
3. Check whether the JDK API supports the required operations.
4. Evaluate custom attribute handling.
5. Compare performance and memory usage.
6. Validate generated bytecode.
7. Test compatibility with supported JDK versions.
8. Migrate incrementally where there is a clear benefit.

For libraries that support Java 21 or earlier, retain an appropriate compatibility strategy because the standard Class-File API is available only from Java 24.

### 9. Summary

The Class-File API introduces a standard mechanism for parsing, generating, and transforming Java class files.

Its primary abstractions include:

* `ClassFile` — the main API entry point.
* `ClassModel` — an immutable representation of a parsed class.
* `ClassBuilder` — constructs class files.
* `FieldBuilder`, `MethodBuilder`, and `CodeBuilder` — construct individual class-file structures.
* `ClassTransform`, `MethodTransform`, and `CodeTransform` — transform class-file elements.
* `ClassFile.verify()` — checks class-file verification errors.

For backend developers, the API is most relevant when building framework extensions, instrumentation agents, bytecode-processing tools, or custom build-time transformations.

Most application developers will not need to interact with it directly. However, it is an important platform capability because it provides the JDK with a supported foundation for bytecode tooling.

The API was finalized in Java 24 and is available in Java 25 without preview flags or external dependencies.

### 10. References

* [JEP 484 — Class-File API](https://openjdk.org/jeps/484)
* [JEP 466 — Class-File API (Second Preview)](https://openjdk.org/jeps/466)
* [JEP 457 — Class-File API (Preview)](https://openjdk.org/jeps/457)
* [Java SE 25 API — java.lang.classfile](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/classfile/package-summary.html)
* [Java SE 25 API — ClassFile](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/classfile/ClassFile.html)
* [Java SE 25 API — ClassModel](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/classfile/ClassModel.html)
* [Java SE 25 API — ClassBuilder](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/classfile/ClassBuilder.html)
* [Java SE 25 API — ClassTransform](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/classfile/ClassTransform.html)
* [Java Virtual Machine Specification — Chapter 4: The class File Format](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html)
