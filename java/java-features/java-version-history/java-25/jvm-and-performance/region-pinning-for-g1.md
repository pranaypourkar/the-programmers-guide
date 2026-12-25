# Region Pinning for G1 (JEP 423)

**JEP:** 423\
**Status:** Final\
**Introduced:** Java 22\
**Category:** JVM and Performance\
**Affected component:** G1 Garbage Collector

### 1. Overview

Region Pinning for G1 is a garbage collection enhancement introduced in Java 22.

It improves G1's behavior when Java applications interact with native code through the Java Native Interface (JNI).

Before this enhancement, G1 could not perform garbage collection while a Java thread was executing certain JNI critical regions. This could delay garbage collection and increase application latency.

Java 22 introduces region pinning, allowing G1 to continue garbage collection while keeping regions containing objects accessed by native code in place.

This means:

* Java threads using JNI critical regions no longer prevent G1 garbage collection from running.
* G1 can collect other eligible regions while pinned regions remain stationary.
* Garbage collection is less likely to be delayed by native code holding references to Java objects.

The enhancement is particularly relevant to applications that use JNI libraries for native processing, including image processing, cryptography, compression, and numerical computation.

### 2. Problem Statement

#### 2.0 Understanding JNI

JNI stands for Java Native Interface. It is a technology that allows Java programs to communicate with code written in other programming languages, mainly C and C++.

In simple words: Imagine you have a Java application, but you want to use a function written in C. JNI allows Java to call that C function.

<figure><img src="../../../../../.gitbook/assets/image (548).png" alt=""><figcaption></figcaption></figure>

##### JNI example

Step 1: Create a Java class

```
public class HelloJNI {

    public native void sayHello();

    static {
        System.loadLibrary("hello");
    }

    public static void main(String[] args) {
        new HelloJNI().sayHello();
    }
}
```

Step 2: Compile Java code

bash

```
javac -h . HelloJNI.java
```

This generates a JNI C/C++ header file.

Step 3: Implement native C code

```
#include <jni.h>
#include "HelloJNI.h"
#include <stdio.h>

JNIEXPORT void JNICALL
Java_HelloJNI_sayHello(JNIEnv *env, jobject obj) {

    printf("Hello from Native C!\n");
}
```

Step 4: Compile native library

```
gcc -shared -fPIC \
-I"$JAVA_HOME/include" \
-I"$JAVA_HOME/include/linux" \
hello.c -o libhello.so
```

For Windows, compile a DLL named `hello.dll`.

Step 5: Run Java application

bash

```
java -Djava.library.path=. HelloJNI
```

Output:

text

```
Hello from Native C!
```

#### 2.1 Understanding JNI Critical Regions

JNI allows Java applications to interact with native code written in languages such as C and C++.

For example, native code may need direct access to a Java array to perform computationally intensive operations without repeatedly accessing individual elements through JNI calls.

JNI provides functions such as:

* `GetPrimitiveArrayCritical()`
* `ReleasePrimitiveArrayCritical()`
* `GetStringCritical()`
* `ReleaseStringCritical()`

These functions allow native code to access primitive array or string contents through a pointer.

Consider the following simplified native-code workflow:

```
JNIEXPORT void JNICALL
Java_NativeProcessor_process(
        JNIEnv *env,
        jobject instance,
        jintArray input) {

    jint *elements = (*env)->GetPrimitiveArrayCritical(
            env,
            input,
            NULL
    );

    if (elements == NULL) {
        return;
    }

    // Process array contents using native code.

    (*env)->ReleasePrimitiveArrayCritical(
            env,
            input,
            elements,
            0
    );
}
```

The pointer returned by `GetPrimitiveArrayCritical()` is valid only until the corresponding release operation.

Depending on the JVM implementation, the JVM may pin the underlying Java object or provide a copy of its contents.

When the object is pinned, the garbage collector must not move it while native code is accessing it through that pointer.

#### 2.2 The Problem Before Java 22

G1 is a moving garbage collector. It can relocate objects between heap regions during garbage collection to reclaim memory and reduce fragmentation.

However, moving an object while native code holds a pointer to its contents would invalidate that pointer.

Before region pinning, G1 handled JNI critical regions conservatively by preventing garbage collection while such regions were active.

This introduced several problems:

* Garbage collection could be delayed by native code.
* Application threads might experience additional latency when garbage collection was required.
* Long-running JNI critical regions could interfere with garbage collection progress.
* Memory pressure could increase if garbage collection was delayed.

For applications that frequently interact with native libraries, this behavior could affect latency and throughput.

### 3. What’s New in Java 22

JEP 423 introduces region pinning for G1.

Instead of preventing garbage collection entirely, G1 can keep the relevant heap regions pinned while continuing collection work elsewhere.

The main improvement is that garbage collection no longer needs to be disabled simply because a Java thread is executing a JNI critical region.

This enhancement changes G1's internal garbage collection behavior. It does not introduce a new Java language feature or application-facing API.

### 4. How It Works

#### 4.1 Before Java 22

Consider an application where a Java thread enters a JNI critical region.

```
Java Application
       |
       v
JNI Critical Region
       |
       v
Native Code Holds Java Object Pointer
       |
       v
G1 Cannot Safely Relocate Object
       |
       v
Garbage Collection Delayed
       |
       v
JNI Critical Region Ends
       |
       v
Garbage Collection Can Proceed
```

The collector had to avoid moving objects while native code might still be accessing their memory through a pointer.

This could delay garbage collection until the critical region ended.

#### 4.2 Java 22 Onwards

With region pinning, G1 can keep the relevant heap regions stationary and continue collecting other regions.

```
Java Application
       |
       v
JNI Critical Region
       |
       v
Native Code Holds Java Object Pointer
       |
       v
G1 Pins Relevant Heap Region
       |
       +---------------------------+
       |                           |
       v                           v
Pinned Region Remains         Other Eligible Regions
Stationary                    Can Be Collected
       |                           |
       |                           v
       |                      Garbage Collection
       |                           |
       +---------------------------+
                   |
                   v
          JNI Critical Region Ends
                   |
                   v
          Region Can Be Reclaimed
          or Relocated in Later GC
```

The important distinction is that G1 no longer needs to stop all garbage collection activity because of an active JNI critical region.

#### 4.3 What Does Region Pinning Mean?

G1 divides the Java heap into regions.

During garbage collection, objects may be evacuated from one region to another.

When native code accesses an object through a JNI critical region, the region containing that object may need to remain stationary.

G1 pins the relevant region so that objects accessed through native pointers are not relocated while those pointers remain valid.

Other eligible regions can still participate in garbage collection.

Region pinning is therefore more targeted than disabling garbage collection entirely.

#### 4.4 What Happens After the Native Operation?

When native code releases the critical reference using the corresponding JNI release function, the object is no longer required to remain stationary for that critical region.

The JVM can subsequently manage the region according to normal G1 garbage collection rules.

Pinning does not mean that the object is permanently fixed in memory.

### 5. Practical Backend Use Cases

This enhancement is most relevant to backend applications that use native libraries through JNI.

Ordinary Java applications that do not use JNI critical regions are unlikely to benefit directly from this particular change.

#### 5.1 Image and Document Processing

Applications that process large images or documents may use native libraries for:

* Image decoding and encoding
* PDF processing
* Image transformations
* Document compression

These libraries may access Java arrays or strings through JNI.

Region pinning allows G1 to continue collecting other eligible heap regions while such native operations are active.

#### 5.2 Cryptographic Processing

Some cryptographic libraries use native implementations for computationally intensive operations.

For example:

* Encryption and decryption
* Hash calculations
* Signature generation
* Bulk cryptographic operations

If the native implementation uses JNI critical regions, region pinning can reduce the impact those operations have on G1 garbage collection.

#### 5.3 Compression and Data Processing

Native compression libraries may process large byte arrays using JNI.

Examples include:

* Data compression and decompression
* Native serialization libraries
* High-performance binary processing
* Numerical and scientific computation

Region pinning can help avoid globally delaying G1 garbage collection while these operations access Java heap objects through critical pointers.

#### 5.4 Applications Using Native Integrations

Backend services may depend on third-party libraries that internally use JNI.

Examples include:

* Database drivers with native components
* Native networking libraries
* Hardware integration libraries
* Native data-processing engines

The application developer may not directly write JNI code, but the behavior can still matter if a dependency uses JNI critical regions.

**Important:** These are potential use cases, not guaranteed performance improvements. The benefit depends on whether the native implementation actually uses the relevant JNI critical-region operations and on the application's memory and GC behavior.

### 6. Advantages

1. **Reduced garbage collection delays:** G1 can continue collection while JNI critical regions are active.
2. **Improved latency characteristics:** Java threads are less likely to experience delays caused by garbage collection being blocked by native operations.
3. **Targeted pinning:** Only relevant heap regions need to remain stationary rather than preventing all collection activity.
4. **Better native integration:** Applications using JNI-based processing can coexist more effectively with G1 garbage collection.
5. **No application API changes:** Existing Java and JNI application code does not need to adopt a new Java API to benefit from the enhancement.

### 7. Limitations and Considerations

#### 7.1 G1-Specific Enhancement

JEP 423 specifically improves the G1 garbage collector.

Do not assume that the same implementation behavior applies to ZGC, Shenandoah, or other collectors.

#### 7.2 Not a General JNI Performance Optimization

The enhancement specifically addresses the interaction between G1 garbage collection and JNI critical regions.

It does not automatically improve:

* All JNI method calls
* Native memory allocation
* Java-to-native transition overhead
* Native algorithm performance
* Network or database latency

Applications that do not use the relevant JNI operations may see no measurable benefit.

#### 7.3 Pinned Regions Still Have Constraints

A pinned region cannot be relocated while it is required by native code.

G1 must account for pinned regions when performing collection and evacuation.

Excessive or prolonged pinning can reduce the collector's flexibility and may affect collection efficiency.

#### 7.4 JNI Critical Regions Must Remain Short

Region pinning does not remove JNI programming restrictions.

Native code should still:

* Keep critical regions as short as possible.
* Release acquired pointers promptly.
* Avoid blocking operations while holding critical pointers.
* Avoid arbitrary JNI calls inside critical regions.
* Avoid operations that may cause deadlocks or require garbage collection.

The JNI specification places restrictions on what native code should do between acquiring and releasing a critical pointer.

Region pinning should not be treated as permission to hold critical pointers indefinitely.

#### 7.5 Performance Must Be Measured

The enhancement is intended to reduce latency caused by JNI critical regions delaying garbage collection.

Actual performance depends on:

* Duration of JNI critical regions
* Number of pinned regions
* Heap size and allocation rate
* G1 collection behavior
* Native library implementation
* Application workload

Benchmark the actual workload before attributing a latency improvement to region pinning.

### 8. Compatibility and Migration

#### Java Version History

| Java Version | Status    | Reference      |
| ------------ | --------- | -------------- |
| Java 22      | Final     | JEP 423        |
| Java 23      | Available | Included in G1 |
| Java 24      | Available | Included in G1 |
| Java 25      | Available | Included in G1 |

Region pinning was delivered as a permanent G1 enhancement in Java 22.

#### Migration Considerations

No source-code migration is required.

Applications using G1 on Java 22 or later automatically benefit from the improved behavior when the relevant JNI critical-region conditions occur.

For migration from Java 21:

* Upgrade the runtime to Java 22 or later.
* Verify that G1 is the active garbage collector.
* Review native libraries that use JNI critical-region operations.
* Monitor garbage collection logs and application latency.
* Benchmark workloads involving native processing.

There is no preview flag or additional Maven dependency required.

#### Verifying the Active Garbage Collector

Check the JVM command line:

```
java -XX:+PrintCommandLineFlags -version
```

For an explicitly configured G1 collector:

```
java -XX:+UseG1GC -jar application.jar
```

G1 is the default garbage collector in standard server-class HotSpot configurations, but verify the actual runtime configuration rather than assuming it.

#### Monitoring Garbage Collection

Enable unified JVM logging:

```
java \
  -Xlog:gc*,safepoint:file=gc.log:time,uptime,level,tags \
  -jar application.jar
```

Review the logs for:

* GC frequency
* GC pause durations
* Allocation behavior
* Evacuation failures
* Overall heap utilization

These logs help evaluate garbage collection behavior, but they do not by themselves prove that a particular collection was affected by JNI region pinning.

### 9. Summary

Region Pinning for G1 improves the interaction between G1 garbage collection and JNI critical regions.

Before Java 22, G1 could delay garbage collection while native code held pointers to Java heap objects through critical JNI operations.

Java 22 introduces targeted region pinning, allowing G1 to keep relevant regions stationary while continuing garbage collection elsewhere.

For backend applications, this is particularly relevant when native libraries perform image processing, cryptographic operations, compression, or other data-intensive work through JNI.

**Key takeaway:** Region Pinning for G1 is a JVM-level garbage collection improvement. It reduces the need to delay G1 garbage collection during JNI critical regions without requiring application code changes.

### 10. References

* [JEP 423 – Region Pinning for G1](https://openjdk.org/jeps/423)
* [Oracle JDK 22 Release Notes](https://www.oracle.com/java/technologies/javase/22all-relnotes.html)
* [Java 25 JNI Specification – Design Overview](https://docs.oracle.com/en/java/javase/25/docs/specs/jni/design.html)
* [Java 25 Troubleshooting Guide – JNI Critical Regions](https://docs.oracle.com/en/java/javase/25/troubleshoot/troubleshooting-guide.pdf)
* [Java 25 G1 Garbage Collector Tuning Guide](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-g1-garbage-collector1.html)
