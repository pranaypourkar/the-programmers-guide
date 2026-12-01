# Foreign Function & Memory API

**JEP:** 454\
**Status:** Final\
**Introduced:** Java 19 (Incubator)\
**Finalized:** Java 22\
**Package:** `java.lang.foreign`

**Evolution history:**

| Java Version | JEP     | Status           |
| ------------ | ------- | ---------------- |
| Java 19      | JEP 424 | First Incubator  |
| Java 20      | JEP 434 | Second Incubator |
| Java 21      | JEP 442 | Third Preview    |
| Java 22      | JEP 454 | Final            |

***

### 1. Overview

The Foreign Function & Memory (FFM) API enables Java applications to interact with code and memory outside the Java Virtual Machine (JVM).

It provides two major capabilities:

1. **Foreign Function Access:** Call functions implemented in native libraries such as C and C++ directly from Java.
2. **Foreign Memory Access:** Allocate, access, and manage memory outside the Java heap, with explicit memory-lifetime management.

Historically, Java applications relied primarily on the Java Native Interface (JNI) to interact with native code. JNI requires native method declarations and often additional C or C++ code to bridge Java and native implementations.

The FFM API provides a more direct and structured alternative for many of these use cases.

It introduces several important abstractions:

<table data-header-hidden><thead><tr><th width="237.5"></th><th></th></tr></thead><tbody><tr><td>API</td><td>Responsibility</td></tr><tr><td><code>MemorySegment</code></td><td>Represents a contiguous region of memory</td></tr><tr><td><code>Arena</code></td><td>Controls the lifetime of allocated native memory</td></tr><tr><td><code>MemoryLayout</code></td><td>Describes the structure and organization of memory</td></tr><tr><td><code>ValueLayout</code></td><td>Describes primitive values stored in memory</td></tr><tr><td><code>Linker</code></td><td>Links Java code to native functions and vice versa</td></tr><tr><td><code>FunctionDescriptor</code></td><td>Describes the signature of a native function</td></tr><tr><td><code>SymbolLookup</code></td><td>Finds functions and other symbols in native libraries</td></tr></tbody></table>

### 2. Problem Statement

Java applications generally execute within a managed runtime. The JVM manages memory allocation, garbage collection, object lifetimes, and access to Java methods.

However, some applications need to interact with resources outside this managed environment.

Common examples include:

* Calling an existing C or C++ library.
* Integrating with operating-system functionality.
* Processing large amounts of off-heap data.
* Interacting with native database or cryptographic libraries.
* Accessing memory-mapped files.
* Reusing existing native implementations instead of rewriting them in Java.

Before the FFM API, JNI was the conventional mechanism for Java-to-native interoperability.

A simplified JNI implementation requires a Java native method:

```
public class NativeCalculator {

    public native int add(int a, int b);

    static {
        System.loadLibrary("calculator");
    }
}
```

The corresponding native implementation must be written separately using the JNI conventions.

This introduces additional complexity:

* Native method declarations and C/C++ implementations must remain synchronized.
* Developers must understand JNI-specific types and conventions.
* Native memory management can introduce memory-safety issues.
* Platform-specific compilation and library distribution are required.
* Debugging Java-to-native boundaries can be difficult.

The FFM API addresses these challenges by providing a standard Java API for native memory access and function invocation.

### 3. What's New in Java 22

#### 3.1 Foreign Memory Access Through MemorySegment

The `MemorySegment` interface represents a contiguous region of memory.

A segment can represent:

* Native memory allocated outside the Java heap.
* Java heap memory.
* Memory-mapped file regions.

Example:

```
import java.lang.foreign.Arena;
import java.lang.foreign.MemorySegment;

public class NativeMemoryExample {

    public static void main(String[] args) {
        try (Arena arena = Arena.ofConfined()) {

            MemorySegment segment = arena.allocate(1024);

            System.out.println("Memory size: " + segment.byteSize());
        }
    }
}
```

The example allocates 1,024 bytes of native memory.

The memory is associated with the arena. When the arena closes, the native memory is deallocated and the segment becomes invalid.

Unlike a traditional native pointer, a `MemorySegment` carries information about the region's size and lifetime.

This allows the Java runtime to perform important checks before memory access.

#### 3.2 Arena-Based Memory Management

The `Arena` interface controls the lifecycle of native memory segments.

Instead of relying on garbage collection to determine when native memory should be released, developers can explicitly define its lifetime.

Java provides different arena creation methods:

| Arena                | Behaviour                                              | Typical Use                                        |
| -------------------- | ------------------------------------------------------ | -------------------------------------------------- |
| `Arena.ofConfined()` | Access restricted to the thread that created the arena | Thread-local native operations                     |
| `Arena.ofShared()`   | Supports access from multiple threads                  | Shared native memory                               |
| `Arena.ofAuto()`     | Automatically managed lifetime                         | Memory whose lifetime can be managed automatically |
| `Arena.global()`     | Global lifetime; cannot be closed                      | Long-lived native memory                           |

Example using a confined arena:

```
import java.lang.foreign.Arena;
import java.lang.foreign.MemorySegment;

public class ArenaExample {

    public static void main(String[] args) {

        try (Arena arena = Arena.ofConfined()) {

            MemorySegment segment = arena.allocate(1024);

            System.out.println(segment.byteSize());
        }

        // The arena is closed here.
        // The allocated native memory is no longer accessible.
    }
}
```

The try-with-resources construct ensures deterministic cleanup.

An arena is particularly useful when an operation allocates several native memory segments that should all share the same lifetime.

#### 3.3 Structured Memory Access Through MemoryLayout

Native applications often use structured memory representations such as C structs.

The FFM API provides `MemoryLayout` to describe the organization of memory.

For example, a C structure:

```
struct Point {
    int x;
    int y;
};
```

Can be represented in Java:

```
import java.lang.foreign.GroupLayout;
import java.lang.foreign.MemoryLayout;
import java.lang.foreign.ValueLayout;

import static java.lang.foreign.MemoryLayout.structLayout;

public class PointLayout {

    static final GroupLayout POINT_LAYOUT = structLayout(
        ValueLayout.JAVA_INT.withName("x"),
        ValueLayout.JAVA_INT.withName("y")
    );
}
```

The layout describes two integer fields.

The FFM API can calculate:

* Total memory size.
* Field offsets.
* Alignment requirements.
* Nested structure layouts.

This is useful when Java needs to read or write native data structures.

#### 3.4 Accessing Memory Using ValueLayout

`ValueLayout` describes primitive values stored in a memory segment.

For example, the following code allocates memory for an integer and writes a value into it:

```
import java.lang.foreign.Arena;
import java.lang.foreign.MemorySegment;
import java.lang.foreign.ValueLayout;

public class MemoryAccessExample {

    public static void main(String[] args) {

        try (Arena arena = Arena.ofConfined()) {

            MemorySegment segment = arena.allocate(ValueLayout.JAVA_INT);

            segment.set(ValueLayout.JAVA_INT, 0, 100);

            int value = segment.get(ValueLayout.JAVA_INT, 0);

            System.out.println(value);
        }
    }
}
```

The layout defines the data type, size, alignment, and byte order used for memory access.

This is more structured than manually manipulating native addresses.

#### 3.5 Foreign Function Access Through Linker

The `Linker` interface enables Java code to invoke native functions.

A native function can be exposed to Java as a `MethodHandle`.

The general process is:

1. Obtain the native linker.
2. Locate the native function using `SymbolLookup`.
3. Describe the function signature using `FunctionDescriptor`.
4. Create a downcall method handle.
5. Invoke the method handle from Java.

The following example invokes the C standard library function `strlen`.

C function signature:

```
size_t strlen(const char *str);
```

Java implementation:

```
import java.lang.foreign.Arena;
import java.lang.foreign.FunctionDescriptor;
import java.lang.foreign.Linker;
import java.lang.foreign.MemorySegment;
import java.lang.foreign.SymbolLookup;
import java.lang.foreign.ValueLayout;
import java.lang.invoke.MethodHandle;

public class StringLengthExample {

    public static void main(String[] args) throws Throwable {

        Linker linker = Linker.nativeLinker();

        SymbolLookup stdlib = linker.defaultLookup();

        MethodHandle strlen = linker.downcallHandle(
            stdlib.findOrThrow("strlen"),
            FunctionDescriptor.of(
                ValueLayout.JAVA_LONG,
                ValueLayout.ADDRESS
            )
        );

        try (Arena arena = Arena.ofConfined()) {

            MemorySegment cString = arena.allocateFrom("Hello");

            long length = (long) strlen.invokeExact(cString);

            System.out.println("Length: " + length);
        }
    }
}
```

**Platform consideration:** This example uses `JAVA_LONG` for the native `size_t` return value and is intended for a Linux/x64 ABI. Native type mappings must match the platform's C ABI. Do not assume that every C type maps to the same Java layout on every operating system and processor.

The example demonstrates the core FFM abstractions:

| Abstraction             | Purpose                                                 |
| ----------------------- | ------------------------------------------------------- |
| `Linker.nativeLinker()` | Obtains a linker for the current native platform        |
| `defaultLookup()`       | Looks up symbols in commonly available native libraries |
| `findOrThrow("strlen")` | Resolves the native function                            |
| `FunctionDescriptor`    | Describes the function signature                        |
| `downcallHandle()`      | Creates a Java method handle for the native function    |
| `Arena`                 | Manages the lifetime of the native string               |
| `invokeExact()`         | Invokes the native function                             |

#### 3.6 Downcalls and Upcalls

The FFM API supports two directions of interoperability.

**Downcall: Java to native code**

A downcall occurs when Java invokes a function implemented in a native library.

Example:

```
Java Application
       |
       v
MethodHandle
       |
       v
FFM Linker
       |
       v
Native Function (C/C++)
```

Typical use cases:

* Calling an existing C library.
* Using operating-system native functionality.
* Integrating with native cryptographic or image-processing libraries.

**Upcall: Native code to Java**

An upcall occurs when native code invokes a Java method through a native function pointer.

The FFM API provides `Linker.upcallStub()` to create such a function pointer.

Conceptual flow:

```
Native Function (C/C++)
       |
       v
Java Function Pointer
       |
       v
FFM Upcall Stub
       |
       v
Java MethodHandle
       |
       v
Java Application
```

Upcalls are useful when a native library expects a callback implemented in Java.

For example, a native sorting function might require a comparison callback. Java can provide the callback through an upcall stub.

The lifetime of the upcall stub must be managed carefully. The arena associated with the stub must remain alive for as long as native code might invoke it.

#### 3.7 Restricted Methods and Native Access

Some FFM operations are inherently unsafe because they expose native functionality or manipulate memory whose validity cannot be fully verified by the JVM.

Examples include:

* `Linker.downcallHandle()`
* `Linker.upcallStub()`
* `SymbolLookup.libraryLookup()`
* `MemorySegment.reinterpret()`

These are classified as restricted methods.

In Java 25, native access should be explicitly enabled for the application or module using these operations.

For classpath applications:

```
java --enable-native-access=ALL-UNNAMED StringLengthExample
```

For named modules:

```
java --enable-native-access=com.example.nativeintegration \
     -m com.example.nativeintegration/com.example.Main
```

Without native access enabled, restricted operations can generate warnings under the Java 24 and Java 25 native-access policy.

The direction of travel is towards requiring explicit native-access authorization rather than allowing native interoperability silently.

### 4. How It Works

#### 4.1 Memory Segment Lifecycle

A native memory segment has a defined lifetime.

The arena determines when the associated memory is valid.

```
Create Arena
     |
     v
Allocate MemorySegment
     |
     v
Read / Write Memory
     |
     v
Close Arena
     |
     v
Native Memory Released
     |
     v
MemorySegment Invalid
```

This provides deterministic cleanup and reduces the risk of native memory leaks.

Accessing a segment after its associated arena has been closed results in an exception.

#### 4.2 Memory Layout and Data Access

Memory layouts describe how data is organized in memory.

For example:

```
Point Structure
+-------------------+
| x : int (4 bytes) |
+-------------------+
| y : int (4 bytes) |
+-------------------+
```

Java can use a corresponding `GroupLayout` to access the individual fields.

This is particularly useful when interacting with native libraries that expose structures, arrays, and nested data structures.

#### 4.3 Symbol Resolution

A native function must be located before Java can invoke it.

The `SymbolLookup` interface provides different lookup mechanisms:

| Lookup            | Purpose                                                                        |
| ----------------- | ------------------------------------------------------------------------------ |
| `defaultLookup()` | Searches commonly available native libraries                                   |
| `libraryLookup()` | Loads a specified native library and looks up its symbols                      |
| `loaderLookup()`  | Looks up symbols in native libraries associated with the caller's class loader |

Example:

```
try (Arena arena = Arena.ofConfined()) {

    SymbolLookup library = SymbolLookup.libraryLookup(
        "libexample.so",
        arena
    );

    MemorySegment functionAddress =
        library.findOrThrow("calculate");
}
```

The library lookup is associated with the arena. Closing the arena releases the lookup's library association and can unload the library when appropriate.

The library name and file extension are platform-dependent. For example:

* Linux: `libexample.so`
* macOS: `libexample.dylib`
* Windows: `example.dll`

#### 4.4 Function Descriptor

A `FunctionDescriptor` describes a native function's return type and parameter types.

For example, consider:

```
int add(int a, int b);
```

The corresponding Java descriptor is:

```
FunctionDescriptor descriptor =
    FunctionDescriptor.of(
        ValueLayout.JAVA_INT,
        ValueLayout.JAVA_INT,
        ValueLayout.JAVA_INT
    );
```

The first layout represents the return value. The remaining layouts represent the function parameters.

For a function that returns `void`:

```
FunctionDescriptor descriptor =
    FunctionDescriptor.ofVoid(
        ValueLayout.JAVA_INT
    );
```

The descriptor must accurately match the actual native function signature and platform ABI.

An incorrect descriptor can result in undefined behaviour, including JVM crashes or memory corruption.

### 5. Practical Use Cases

#### 5.1 Integrating Existing Native Libraries

A Java application may need to reuse an existing C or C++ library.

Examples include:

* Cryptographic libraries.
* Image and video processing libraries.
* Compression libraries.
* Hardware-specific libraries.
* Scientific computing libraries.

The FFM API can expose suitable native functions directly to Java without requiring a custom JNI bridge for each function.

#### 5.2 High-Performance Memory Processing

Applications that process large datasets may benefit from off-heap memory.

Examples include:

* High-volume data processing.
* Binary protocol parsing.
* Large file processing.
* Memory-mapped data access.
* Native data structures.

`MemorySegment` and `Arena` provide a structured way to allocate and manage such memory.

However, off-heap allocation is not automatically faster than heap allocation. Performance must be measured against the actual workload.

#### 5.3 Memory-Mapped File Processing

The FFM API can represent mapped file regions as memory segments.

For example:

```
import java.lang.foreign.Arena;
import java.lang.foreign.MemorySegment;
import java.nio.channels.FileChannel;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;

public class MappedFileExample {

    public static void main(String[] args) throws Exception {

        Path file = Path.of("data.bin");

        try (FileChannel channel = FileChannel.open(
                file,
                StandardOpenOption.READ
        );
             Arena arena = Arena.ofConfined()) {

            MemorySegment segment = channel.map(
                FileChannel.MapMode.READ_ONLY,
                0,
                channel.size(),
                arena
            );

            System.out.println(
                "Mapped file size: " + segment.byteSize()
            );
        }
    }
}
```

The mapped memory segment is associated with the arena, which controls its lifetime.

This can be useful when processing large files without reading the entire file into a Java heap buffer.

#### 5.4 Native Cryptographic Integration

Some environments use native cryptographic implementations for specialized algorithms or hardware acceleration.

The FFM API can provide a Java interface to suitable native functions while retaining explicit control over memory and function linkage.

Native cryptographic integration still requires careful handling of:

* Native library compatibility.
* Key and buffer lifetimes.
* Memory cleanup.
* Error handling.
* Platform-specific ABI differences.
* Security review of native code.

#### 5.5 Backend Systems with Native Dependencies

For backend engineers, FFM can be useful when integrating a Java service with an existing native component.

For example:

```
Spring Boot Service
        |
        v
Java Integration Layer
        |
        v
FFM API
        |
        v
Native C/C++ Library
```

The Java integration layer can encapsulate the native calls behind a normal Java interface.

This keeps the rest of the application independent of native memory details and function descriptors.

FFM should be introduced only when there is a concrete integration or performance requirement. It is not a replacement for ordinary Java service-to-service communication or standard Java libraries.

### 6. Advantages

* **Reduced JNI boilerplate:** Native functions can be linked directly from Java without writing a JNI bridge for every operation.
* **Structured memory access:** `MemorySegment` and `MemoryLayout` provide explicit representations of native memory.
* **Deterministic cleanup:** Arenas provide controlled memory lifetimes and deterministic deallocation.
* **Platform-aware linking:** The native linker uses the calling convention of the current operating system and processor.
* **Java API integration:** Native functions can be exposed through `MethodHandle` instances.
* **Improved safety checks:** Segment bounds, lifetime, and thread-access constraints can be checked by the API.
* **Native library reuse:** Existing native libraries can be integrated without rewriting their implementations.

### 7. Limitations and Considerations

#### 7.1 Native Code Is Still Unsafe

The FFM API provides safer abstractions, but it cannot make arbitrary native code safe.

Incorrect function descriptors, invalid pointers, and incorrect memory layouts can still cause:

* JVM crashes.
* Memory corruption.
* Unexpected native behaviour.
* Security vulnerabilities.

Treat native integration as a security-sensitive boundary.

#### 7.2 Native Access Must Be Enabled

Restricted operations require explicit native access authorization.

For classpath applications, this commonly means:

```
--enable-native-access=ALL-UNNAMED
```

For modular applications, enable access only for the modules that need it.

#### 7.3 Platform and ABI Dependencies

Native libraries are generally platform-specific.

Differences may include:

* Operating-system conventions.
* CPU architecture.
* Native data type sizes.
* Struct alignment and padding.
* Calling conventions.
* Library naming and loading behaviour.

A function descriptor must match the native ABI of the target environment.

#### 7.4 Memory Lifetime Management

A `MemorySegment` cannot safely be used after its associated arena has been closed.

Developers must ensure that:

* Native memory remains valid while it is being accessed.
* Memory is not released while another thread is using it.
* Shared memory is managed with an appropriate shared arena.
* Native callbacks do not outlive their upcall stubs.

#### 7.5 Thread-Safety

A confined arena restricts memory access to its owning thread.

Use a shared arena when memory must be accessed across multiple threads.

Even with a shared arena, synchronization and safe concurrent access remain the application's responsibility.

#### 7.6 Not a Universal Replacement for JNI

The FFM API covers many common native interoperability scenarios, but JNI remains part of the Java platform.

Existing JNI integrations do not need to be migrated automatically.

Evaluate migration based on the native library, performance requirements, compatibility, and maintenance cost.

#### 7.7 Native Library Deployment

The native library must be available for the target operating system and architecture.

The application must also account for:

* Library installation and distribution.
* Native library dependencies.
* Runtime library search paths.
* Container image compatibility.
* Native library versioning.

For containerized backend applications, ensure the runtime image contains the correct native libraries and their operating-system dependencies.

### 8. Compatibility and Migration

#### 8.1 Java Version Compatibility

| Java Version | Status           |
| ------------ | ---------------- |
| Java 19      | Incubator        |
| Java 20      | Second Incubator |
| Java 21      | Third Preview    |
| Java 22      | Final            |
| Java 23–25   | Final API        |

Java 22 and later provide the finalized API without preview flags.

#### 8.2 Migration from JNI

Existing JNI implementations do not need to be migrated immediately.

A migration assessment should consider:

1. Identify native methods and their corresponding C/C++ implementations.
2. Determine whether the native functions can be called using FFM.
3. Map native data structures to `MemoryLayout` definitions.
4. Define correct `FunctionDescriptor` instances.
5. Introduce a Java integration layer around native calls.
6. Validate memory ownership and lifetime.
7. Test on every supported operating system and processor architecture.
8. Benchmark the FFM implementation against the existing JNI implementation.

#### 8.3 Maven Configuration

The FFM API is included in the `java.base` module.

For a Java 25 Maven application:

```
<properties>
    <maven.compiler.release>25</maven.compiler.release>
</properties>
```

No additional Maven dependency or preview flag is required.

However, the application must enable native access at runtime when it uses restricted FFM operations.

For example:

```
java --enable-native-access=ALL-UNNAMED \
     -jar application.jar
```

For Spring Boot deployments, this option must be included in the JVM startup configuration, such as the container entry point or deployment configuration.

### 9. Summary

The Foreign Function & Memory API provides a modern Java mechanism for interacting with native code and memory outside the JVM.

Its primary capabilities include:

* Accessing native memory through `MemorySegment`.
* Managing native memory through `Arena`.
* Describing native structures using `MemoryLayout`.
* Calling native functions through `Linker` and `MethodHandle`.
* Resolving native symbols through `SymbolLookup`.
* Supporting callbacks from native code through upcall stubs.

For backend applications, FFM is particularly relevant when integrating existing native libraries, processing off-heap data, or accessing platform-specific functionality.

It is a finalized Java API from Java 22 and can be used in Java 25 without preview flags. However, native access must be explicitly enabled for restricted operations, and native integration continues to require careful memory, ABI, and security management.

### 10. References

* [JEP 454 — Foreign Function & Memory API](https://openjdk.org/jeps/454)
* [Java SE 25 — Foreign Function & Memory API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/package-summary.html)
* [Java SE 25 — Memory Segments and Arenas](https://docs.oracle.com/en/java/javase/25/core/memory-segments-and-arenas.html)
* [Java SE 25 — Linker API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/Linker.html)
* [Java SE 25 — SymbolLookup API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/SymbolLookup.html)
* [Java SE 25 — Restricted Methods](https://docs.oracle.com/en/java/javase/25/core/restricted-methods.html)
* [JEP 472 — Prepare to Restrict the Use of JNI](https://openjdk.org/jeps/472)
