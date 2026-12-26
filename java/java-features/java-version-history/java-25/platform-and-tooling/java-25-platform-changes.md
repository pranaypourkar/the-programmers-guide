# Java 25 Platform Changes

Java 25 includes several platform changes that are important when upgrading existing Java applications, maintaining backend services, and managing runtime environments.

Unlike language and API enhancements, these changes primarily affect deprecated functionality, native-code interoperability, security mechanisms, and supported hardware architectures.

This page covers four important JEPs:

| JEP     | Feature                                                     | Introduced in | Change                        |
| ------- | ----------------------------------------------------------- | ------------- | ----------------------------- |
| JEP 486 | Permanently Disable the Security Manager                    | Java 24       | Security Manager disabled     |
| JEP 472 | Prepare to Restrict the Use of JNI                          | Java 24       | Native-access warnings        |
| JEP 498 | Warn upon Use of Memory-Access Methods in `sun.misc.Unsafe` | Java 24       | Runtime warnings              |
| JEP 503 | Remove the 32-bit x86 Port                                  | Java 25       | Linux 32-bit x86 port removed |

These changes are particularly relevant when migrating applications and dependencies from Java 21 to Java 25.

***

### 1. JEP 486 – Permanently Disable the Security Manager

**Status:** Final\
**Introduced in:** Java 24\
**Category:** Platform Security

#### 1.1 Overview

The Java Security Manager was originally designed to restrict the operations that Java applications could perform.

It provided a permission-based security mechanism that could control access to resources such as:

* Files and directories.
* Network connections.
* System properties.
* Runtime operations.
* Class loading and other sensitive operations.

For example, a custom Security Manager could prevent an application from accessing a particular file or opening a network connection without the required permission.

However, the Security Manager became increasingly difficult to maintain and was rarely used as the primary security mechanism in modern server-side applications.

It was deprecated for removal in Java 17 through JEP 411.

Java 24 takes the next step through JEP 486 by permanently disabling the Security Manager.

#### 1.2 What's Changed

Before Java 24, applications could install a Security Manager using:

```
System.setSecurityManager(new SecurityManager());
```

They could also enable it through JVM arguments:

```
java -Djava.security.manager -jar application.jar
```

Starting with Java 24, enabling or installing a Security Manager is no longer supported.

Attempting to enable it during JVM startup causes the JVM to terminate with an error.

For example:

```
Error occurred during initialization of VM

A command line option has attempted to allow or enable
the Security Manager. Enabling a Security Manager is not supported.
```

Installing a Security Manager programmatically also fails:

```
System.setSecurityManager(new SecurityManager());
```

This throws:

```
UnsupportedOperationException:
Setting a Security Manager is not supported
```

#### 1.3 Impact on Existing Applications

The Security Manager API remains present for compatibility in Java 24 and Java 25, but its functionality is disabled.

Some APIs have changed their behavior:

| API                                  | Behavior in Java 24+                                           |
| ------------------------------------ | -------------------------------------------------------------- |
| `System.setSecurityManager()`        | Throws `UnsupportedOperationException`                         |
| `System.getSecurityManager()`        | Returns `null`                                                 |
| `SecurityManager.checkPermission()`  | Throws `AccessControlException`                                |
| `AccessController.doPrivileged()`    | Executes the action without Security Manager permission checks |
| Security Manager-specific properties | Ignored                                                        |

The system policy file `$JAVA_HOME/conf/security/java.policy` is also removed.

The Security Manager API is planned for removal in a future JDK release.

#### 1.4 Practical Example

Consider a legacy library that checks whether a Security Manager is installed before performing an operation:

```
SecurityManager securityManager =
        System.getSecurityManager();

if (securityManager != null) {
    securityManager.checkPermission(
            new RuntimePermission("accessDeclaredMembers")
    );
}
```

In Java 24 and later, `System.getSecurityManager()` returns `null`.

Consequently, the permission-checking branch is skipped.

This is an important compatibility consideration: applications must not assume that Security Manager-based checks provide protection.

#### 1.5 Migration Considerations

If your application or dependencies use the Security Manager, identify and remove those dependencies.

Recommended actions:

1. Search application code for `System.setSecurityManager()` and `System.getSecurityManager()`.
2. Search for custom classes extending `SecurityManager`.
3. Review usage of `AccessController`, `AccessControlContext`, and `Policy`.
4. Check whether third-party libraries depend on Security Manager behavior.
5. Remove JVM arguments such as `-Djava.security.manager`.
6. Replace any actual resource-isolation requirements with appropriate operating-system or deployment-level controls.

Possible alternatives depend on the security requirement:

| Requirement               | Recommended approach                                    |
| ------------------------- | ------------------------------------------------------- |
| File-system isolation     | OS permissions, containers, filesystem restrictions     |
| Network isolation         | Firewall rules, network policies, service mesh controls |
| Process isolation         | Containers, dedicated processes, OS-level sandboxing    |
| Application authorization | Spring Security or application-level authorization      |
| Secret protection         | Secret managers and restricted runtime access           |

There is no direct replacement for the Security Manager. These alternatives address different security boundaries and should be selected according to the threat model.

**Important:** Running an application inside a container does not automatically make arbitrary untrusted Java code safe. Process isolation, permissions, resource limits, and network controls must be configured appropriately.

***

### 2. JEP 472 – Prepare to Restrict the Use of JNI

**Status:** Final\
**Introduced in:** Java 24\
**Category:** Native Interoperability and Platform Security

#### 2.1 Overview

The Java Native Interface (JNI) allows Java applications to interact with native code written in languages such as C and C++.

It is commonly used by libraries that need access to operating-system functionality, native memory, hardware capabilities, or existing native implementations.

For example:

```
public class NativeLibrary {

    static {
        System.loadLibrary("native-library");
    }

    public native int executeNativeOperation();
}
```

JNI is powerful, but native code executes outside the normal Java safety model.

Incorrect native operations can cause:

* JVM crashes.
* Memory corruption.
* Invalid memory access.
* Security and integrity issues.

Java 24 introduces JEP 472 to prepare the platform for stronger restrictions on native-code access.

The goal is to ensure that native access is explicitly authorized rather than silently available to every application.

#### 2.2 What's Changed

Java 24 introduces warnings for restricted JNI operations and aligns JNI behavior with the Foreign Function and Memory (FFM) API.

The affected JNI operations include:

* Loading native libraries using `System.load()` or `System.loadLibrary()`.
* Loading native libraries using `Runtime.load()` or `Runtime.loadLibrary()`.
* Declaring and invoking native methods.

The JVM issues warnings when restricted native access is performed by a module that has not been granted native access.

The default behavior in Java 24 and Java 25 is to allow the operation but issue a warning.

This is a migration step toward a future release where restricted native access will be denied by default.

#### 2.3 Enabling Native Access

Applications that intentionally use JNI or restricted FFM operations can explicitly enable native access.

For applications running on the classpath:

```
java \
  --enable-native-access=ALL-UNNAMED \
  -jar application.jar
```

For applications using named modules:

```
java \
  --enable-native-access=com.example.nativeintegration \
  -m com.example.application/com.example.Main
```

Multiple modules can be specified using comma-separated names:

```
java \
  --enable-native-access=com.example.nativeintegration,com.example.imageprocessing \
  -m com.example.application/com.example.Main
```

This explicitly grants native access to the specified modules.

For classpath-based applications, `ALL-UNNAMED` grants native access to all unnamed modules, so use it only when required.

#### 2.4 Controlling Illegal Native Access

Java 24 introduces the following runtime option:

```
--illegal-native-access=<mode>
```

It controls what happens when a module performs a restricted native-access operation without being granted native access.

| Mode    | Behavior                                                                     |
| ------- | ---------------------------------------------------------------------------- |
| `allow` | Allows the operation without warnings                                        |
| `warn`  | Allows the operation and issues a warning on the first occurrence per module |
| `deny`  | Throws `IllegalCallerException` for each illegal native-access operation     |

The default is `warn`.

For example:

```
java \
  --illegal-native-access=warn \
  -jar application.jar
```

For migration testing, run:

```
java \
  --illegal-native-access=deny \
  -jar application.jar
```

This helps identify operations that depend on native access without explicit authorization.

**Note:** `--illegal-native-access=deny` is a diagnostic and validation option. It is not the default behavior in Java 25.

#### 2.5 Identifying JNI Usage

JNI usage may come from third-party dependencies rather than application code.

The JDK provides the `jnativescan` tool to statically scan application classes and dependencies for JNI usage.

For example:

```
jnativescan --class-path application.jar
```

For dependencies in a directory:

```
jnativescan --class-path "lib/*"
```

The tool helps identify:

* Restricted native library loading methods.
* Native method declarations.
* Libraries that may require explicit native access.

It is useful to include this analysis when upgrading large backend applications.

#### 2.6 JNI vs Foreign Function and Memory API

The Foreign Function and Memory API (FFM) provides a modern way to interact with native code and memory without relying on traditional JNI integration.

| Aspect                 | JNI                                       | FFM API                                                       |
| ---------------------- | ----------------------------------------- | ------------------------------------------------------------- |
| Purpose                | Java-to-native interoperability           | Foreign function calls and foreign memory access              |
| Native implementation  | Usually C/C++ or other native languages   | Can call native functions through method handles              |
| Memory management      | Requires careful native memory management | Provides scoped and managed foreign-memory abstractions       |
| Safety                 | Greater risk of memory and type errors    | Better safety mechanisms, though restricted operations remain |
| Native access controls | Subject to JEP 472 restrictions           | Already has native-access restrictions                        |

The FFM API is the preferred modern alternative for many use cases, but JNI remains a supported interoperability mechanism.

#### 2.7 Practical Backend Use Cases

JNI may be used indirectly by backend applications through:

* Native cryptographic libraries.
* Image and document processing libraries.
* Compression libraries.
* Database drivers or native database clients.
* Networking libraries.
* Hardware-specific integrations.

For example, a Spring Boot application may not contain any explicit `native` method declarations but may depend on a library that loads native code.

Therefore, inspect the complete runtime dependency tree rather than searching only application source code.

#### 2.8 Migration Recommendations

1. Identify JNI usage using `jnativescan`.
2. Review dependencies that load native libraries.
3. Identify which modules genuinely require native access.
4. Enable native access only for those modules.
5. Test with `--illegal-native-access=deny` to find missing declarations.
6. Consider migrating suitable integrations to the FFM API.
7. Validate all native dependencies against the target JDK and operating system.

***

### 3. JEP 498 – Warn upon Use of Memory-Access Methods in sun.misc.Unsafe

**Status:** Final\
**Introduced in:** Java 24\
**Category:** JVM and Memory Safety

#### 3.1 Overview

`sun.misc.Unsafe` is an internal JDK API that has historically been used by frameworks and libraries to perform low-level operations.

Its memory-access methods provide capabilities such as:

* Direct memory access.
* Reading and writing memory at offsets.
* Atomic memory operations.
* Accessing object fields through low-level mechanisms.
* Working with off-heap memory.

Although powerful, these methods bypass many of Java's normal memory-safety guarantees.

The Java platform has gradually introduced supported alternatives, particularly:

* VarHandle API (Java 9).
* Foreign Function and Memory API (Java 22).

The memory-access methods in `sun.misc.Unsafe` were terminally deprecated in Java 23 through JEP 471.

Java 24 introduces JEP 498, which adds runtime warnings when these methods are used.

#### 3.2 What's Changed

When an application invokes a memory-access method in `sun.misc.Unsafe`, the JVM issues a warning on the first occurrence by default.

Example warning:

```
WARNING: A terminally deprecated method in sun.misc.Unsafe
has been called

WARNING: sun.misc.Unsafe::objectFieldOffset has been called
by com.example.SomeLibrary
```

The exact message depends on the method and calling library.

This warning helps developers identify dependencies that still rely on unsupported memory-access functionality.

**Important:** JEP 498 targets memory-access methods, not every method in `sun.misc.Unsafe`.

The class remains available in Java 25, but its memory-access methods are on the removal path.

#### 3.3 Controlling Unsafe Memory Access

Java provides the following JVM option:

```
--sun-misc-unsafe-memory-access=<mode>
```

Available modes:

| Mode    | Behavior                                                                    |
| ------- | --------------------------------------------------------------------------- |
| `allow` | Allows memory-access methods without warnings                               |
| `warn`  | Allows usage and issues a warning on the first occurrence                   |
| `debug` | Allows usage and prints a warning with a stack trace on every occurrence    |
| `deny`  | Disallows memory-access methods by throwing `UnsupportedOperationException` |

The default is `warn`.

Examples:

Allow usage without warnings:

```
java \
  --sun-misc-unsafe-memory-access=allow \
  -jar application.jar
```

Show warnings and stack traces:

```
java \
  --sun-misc-unsafe-memory-access=debug \
  -jar application.jar
```

Identify usage that must be removed:

```
java \
  --sun-misc-unsafe-memory-access=deny \
  -jar application.jar
```

Use `deny` in a controlled test environment to identify dependencies that cannot operate without these methods.

#### 3.4 Why Is Unsafe Being Phased Out?

Consider a low-level memory operation:

```
long offset = unsafe.objectFieldOffset(
        Example.class.getDeclaredField("value")
);

unsafe.putLong(example, offset, 100L);
```

This bypasses normal field access and relies on low-level JVM behavior.

Such functionality is difficult to maintain safely across JVM implementations and changes to object layout or memory management.

Modern Java provides supported APIs for many of these operations.

#### 3.5 Recommended Alternatives

The correct replacement depends on what the application is trying to accomplish.

| Unsafe usage                             | Preferred alternative                                               |
| ---------------------------------------- | ------------------------------------------------------------------- |
| Atomic access to object fields           | `VarHandle`                                                         |
| Atomic and volatile variable access      | `VarHandle`                                                         |
| Memory access with explicit layouts      | FFM API                                                             |
| Native memory allocation and access      | FFM API                                                             |
| Native function calls                    | FFM API                                                             |
| Reading and writing ordinary Java fields | Normal Java access, reflection, or method handles where appropriate |

##### Example: Replacing Low-Level Field Access with VarHandle

Suppose an application needs atomic access to a field.

A supported approach is to use `VarHandle`:

```
import java.lang.invoke.MethodHandles;
import java.lang.invoke.VarHandle;

public class Account {

    private volatile long balance;

    private static final VarHandle BALANCE_HANDLE;

    static {
        try {
            BALANCE_HANDLE = MethodHandles.lookup()
                    .findVarHandle(
                            Account.class,
                            "balance",
                            long.class
                    );
        } catch (ReflectiveOperationException e) {
            throw new ExceptionInInitializerError(e);
        }
    }

    public boolean updateBalance(long expected, long updated) {
        return BALANCE_HANDLE.compareAndSet(
                this,
                expected,
                updated
        );
    }
}
```

This provides supported atomic access without relying on `sun.misc.Unsafe` field offsets.

##### Example: Using the FFM API for Native Memory

For off-heap memory access, the FFM API provides a supported alternative.

```
import java.lang.foreign.Arena;
import java.lang.foreign.MemorySegment;
import java.lang.foreign.ValueLayout;

public class NativeMemoryExample {

    public static void main(String[] args) {
        try (Arena arena = Arena.ofConfined()) {

            MemorySegment segment =
                    arena.allocate(ValueLayout.JAVA_LONG);

            segment.set(ValueLayout.JAVA_LONG, 0, 100L);

            long value =
                    segment.get(ValueLayout.JAVA_LONG, 0);

            System.out.println(value);
        }
    }
}
```

This example allocates native memory within an arena and accesses it through a defined memory layout.

#### 3.6 Impact on Backend Applications

Most application developers do not call `sun.misc.Unsafe` directly.

However, low-level frameworks and libraries may use it internally for performance or memory management.

Examples include:

* Networking frameworks.
* Serialization libraries.
* High-performance collections.
* Memory allocators.
* Concurrency utilities.
* Database and messaging clients.

A dependency upgrade may be sufficient to eliminate the warning if the library maintainers have migrated to supported APIs.

For example, Netty has documented the impact of JEP 498 and the behavior of its different releases when running on Java 24 and later.

#### 3.7 Migration Recommendations

1. Search application source code for `sun.misc.Unsafe`.
2. Review third-party dependencies that use low-level memory operations.
3. Upgrade dependencies to versions that support modern Java memory APIs.
4. Replace direct memory access with `VarHandle` or FFM where appropriate.
5. Run tests using `--sun-misc-unsafe-memory-access=deny`.
6. Verify that application startup and runtime behavior remain correct.

Do not use `--sun-misc-unsafe-memory-access=allow` as a permanent solution. It suppresses warnings but does not address the underlying dependency on unsupported APIs.

***

### 4. JEP 503 – Remove the 32-bit x86 Port

**Status:** Final\
**Introduced in:** Java 25\
**Category:** Platform and Architecture

#### 4.1 Overview

Java has historically supported multiple processor architectures and operating systems.

The 32-bit x86 architecture was one of the supported platforms, allowing Java applications to run on older 32-bit x86 systems.

However, modern Java development increasingly targets 64-bit architectures.

Maintaining legacy architecture support adds complexity to the JDK build, testing, and maintenance process.

Java 25 removes the Linux 32-bit x86 port through JEP 503.

This follows earlier changes:

* Java 21: JEP 449 deprecated the Windows 32-bit x86 port for removal.
* Java 24: JEP 479 removed the Windows 32-bit x86 port.
* Java 24: JEP 501 deprecated the remaining 32-bit x86 port for removal.
* Java 25: JEP 503 removes the Linux 32-bit x86 port.

#### 4.2 What's Changed

Java 25 removes the source code and build support for the Linux 32-bit x86 port.

This means the traditional optimized 32-bit x86 HotSpot port is no longer available.

The architecture-agnostic Zero port remains the only way to run Java programs on 32-bit x86 processors.

Zero is an interpreter-based JVM implementation that avoids architecture-specific JIT compiler support.

It is not equivalent to the normal optimized HotSpot port and should not be considered a general replacement for production deployments that require standard JDK performance and support.

#### 4.3 Impact on Existing Applications

For most modern backend applications, this change has no direct impact.

Typical production deployments already use 64-bit architectures such as:

* x86-64 / AMD64.
* ARM64 / AArch64.

However, applications or build pipelines targeting 32-bit Linux systems must review their deployment environment.

Potentially affected environments include:

* Legacy 32-bit Linux servers.
* Older embedded Linux devices.
* Custom JDK builds targeting 32-bit x86.
* Container images based on 32-bit x86 userlands.
* CI/CD pipelines that build or test for 32-bit x86.

#### 4.4 Verify Runtime Architecture

You can inspect the architecture of the running JVM using:

```
java -XshowSettings:properties -version 2>&1 \
  | grep -E 'os.arch|sun.arch.data.model'
```

Typical 64-bit output:

```
os.arch = amd64
sun.arch.data.model = 64
```

For ARM64:

```
os.arch = aarch64
sun.arch.data.model = 64
```

You can also inspect the operating system architecture:

```
uname -m
```

Typical results:

| Output    | Architecture |
| --------- | ------------ |
| `x86_64`  | 64-bit x86   |
| `aarch64` | 64-bit ARM   |
| `i686`    | 32-bit x86   |
| `i386`    | 32-bit x86   |

#### 4.5 Migration Considerations

If your infrastructure still uses 32-bit x86:

1. Identify all servers, containers, and build agents running 32-bit Linux.
2. Verify the architecture of the installed JDK.
3. Check whether the application has native dependencies compiled specifically for 32-bit x86.
4. Plan migration to a supported 64-bit architecture.
5. Rebuild native libraries and container images for the target architecture.
6. Validate application behavior and performance after migration.

For containerized applications, also verify that the base image and native dependencies support the target architecture.

**Important:** Removing the JDK's 32-bit x86 port does not mean Java applications must be rewritten. The primary concern is the availability of a compatible runtime and native dependencies for the target operating system and architecture.

***

### 5. Combined Migration Checklist

When upgrading backend applications from Java 21 to Java 25, these four changes should be included in the migration assessment.

| Area              | What to check                                             | Recommended action                                  |
| ----------------- | --------------------------------------------------------- | --------------------------------------------------- |
| Security Manager  | Custom Security Manager and permission checks             | Remove dependencies on Security Manager behavior    |
| JNI               | Native library loading and native method declarations     | Identify usage and enable native access selectively |
| `sun.misc.Unsafe` | Memory-access methods used by application or dependencies | Upgrade libraries or migrate to VarHandle / FFM     |
| Architecture      | 32-bit Linux x86 runtime or build targets                 | Move to a supported 64-bit platform                 |

#### 5.1 Suggested Validation Commands

Run the application with strict native-access checks:

```
java \
  --illegal-native-access=deny \
  -jar application.jar
```

Run with strict Unsafe memory-access checks:

```
java \
  --sun-misc-unsafe-memory-access=deny \
  -jar application.jar
```

Inspect the application architecture:

```
java -XshowSettings:properties -version 2>&1 \
  | grep -E 'os.arch|sun.arch.data.model'
```

Scan dependencies for JNI usage:

```
jnativescan --class-path "application.jar:lib/*"
```

These checks should be performed in development or controlled test environments before applying stricter settings to production.

***

### 6. Summary

Java 24 and Java 25 continue the platform's transition away from legacy and unsafe mechanisms.

The four JEPs covered here address different areas:

* **JEP 486:** The Security Manager is permanently disabled. Applications must not rely on it for resource protection.
* **JEP 472:** JNI and FFM native access are subject to explicit native-access controls, preparing the platform for stronger restrictions.
* **JEP 498:** Runtime warnings identify use of unsupported `sun.misc.Unsafe` memory-access methods, encouraging migration to standard APIs.
* **JEP 503:** The Linux 32-bit x86 JDK port is removed, reinforcing the move toward supported 64-bit architectures.

For backend teams, the most important actions are dependency compatibility checks, native-library analysis, memory API migration, and runtime architecture validation.

These changes are generally manageable for modern 64-bit Spring Boot applications, but they should be included in a Java 25 upgrade assessment rather than treated as unrelated platform housekeeping.

### 7. References

#### JEPs

* [JEP 486 – Permanently Disable the Security Manager](https://openjdk.org/jeps/486)
* [JEP 472 – Prepare to Restrict the Use of JNI](https://openjdk.org/jeps/472)
* [JEP 498 – Warn upon Use of Memory-Access Methods in sun.misc.Unsafe](https://openjdk.org/jeps/498)
* [JEP 503 – Remove the 32-bit x86 Port](https://openjdk.org/jeps/503)

#### Official Documentation

* [Security Manager Permanently Disabled – Java 25](https://docs.oracle.com/en/java/javase/25/security/security-manager-is-permanently-disabled.html)
* [Java 25 Migration Guide](https://docs.oracle.com/en/java/javase/25/migrate/migrating-jdk-8-later-jdk-releases.html)
* [Java 25 `java` Command Documentation](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)
* [VarHandle API Documentation](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/invoke/VarHandle.html)
* [Foreign Function and Memory API Documentation](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/package-summary.html)
