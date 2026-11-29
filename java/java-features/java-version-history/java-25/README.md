# Java 25

## Overview

Java 25 is a Long-Term Support (LTS) release that brings significant improvements to the Java platform, covering language enhancements, APIs, concurrency, JVM performance, security, and developer tooling.

This guide explores the major features introduced between Java 22 and Java 25, using **Java 21 LTS as the baseline**.

The objective is to help Java developers understand:

* What has changed since Java 21.
* Which new language features are available.
* What improvements have been introduced to the Java APIs and libraries.
* How JVM and runtime enhancements improve application performance.
* Which features are finalized and which are still in Preview.
* How these changes can be applied in real-world applications.

## Scope and Compatibility

This documentation covers features that are Final or Preview in Java 25.

| Item               | Description                          |
| ------------------ | ------------------------------------ |
| Baseline           | Java 21 LTS                          |
| Target             | Java 25 LTS                          |
| Release range      | Java 22, 23, 24 and 25               |
| Included           | Final and Preview features           |
| Excluded           | Incubator and Experimental features  |
| Primary references | JEPs and official Java documentation |

**Important:** Some features were available as Preview features in Java 21 or earlier releases and became Final in Java 22–25. These are included because they are now finalized capabilities in Java 25.

## Feature Status Legend

| Status  | Description                                                                  |
| ------- | ---------------------------------------------------------------------------- |
| Final   | Standard Java feature. No Preview flag required.                             |
| Preview | Available for evaluation but subject to change. Requires `--enable-preview`. |

## 1. Language Features

Language enhancements that make Java code more expressive, concise, readable, and easier to maintain.

<table data-header-hidden><thead><tr><th width="361"></th><th></th><th></th><th></th></tr></thead><tbody><tr><td>Feature</td><td>Introduced</td><td>JEP</td><td>Status in Java 25</td></tr><tr><td>Unnamed Variables and Patterns</td><td>22</td><td>456</td><td>Final</td></tr><tr><td>Launch Multi-File Source-Code Programs</td><td>22</td><td>458</td><td>Final</td></tr><tr><td>Flexible Constructor Bodies</td><td>25</td><td>513</td><td>Final</td></tr><tr><td>Module Import Declarations</td><td>25</td><td>511</td><td>Final</td></tr><tr><td>Compact Source Files and Instance Main Methods</td><td>25</td><td>512</td><td>Final</td></tr><tr><td>[Preview] Primitive Types in Patterns, instanceof, and switch</td><td>25</td><td>507</td><td>Preview</td></tr></tbody></table>

## 2. APIs and Libraries

New and enhanced Java APIs that simplify application development, improve developer productivity, and provide better abstractions.

| Feature                           | Introduced | JEP | Status in Java 25 |
| --------------------------------- | ---------- | --- | ----------------- |
| Foreign Function & Memory API     | 22         | 454 | Final             |
| Class-File API                    | 24         | 484 | Final             |
| Stream Gatherers                  | 24         | 485 | Final             |
| Scoped Values                     | 25         | 506 | Final             |
| \[Preview] Structured Concurrency | 25         | 505 | Preview           |
| \[Preview] Stable Values          | 25         | 502 | Preview           |

## 3. Security APIs

Cryptographic enhancements and APIs that strengthen application security and support modern cryptographic requirements.

| Feature                                                                     | Introduced | JEP | Status in Java 25 |
| --------------------------------------------------------------------------- | ---------- | --- | ----------------- |
| Quantum-Resistant Module-Lattice-Based Key Encapsulation Mechanism (ML-KEM) | 24         | 496 | Final             |
| Quantum-Resistant Module-Lattice-Based Digital Signature Algorithm (ML-DSA) | 24         | 497 | Final             |
| Key Derivation Function (KDF) API                                           | 25         | 510 | Final             |
| \[Preview] PEM Encodings of Cryptographic Objects                           | 25         | 470 | Preview           |

## 4. JVM and Performance

JVM and runtime improvements focused on application startup, execution efficiency, garbage collection, memory management, and concurrency.

| Feature                                     | Introduced | JEP | Status in Java 25 |
| ------------------------------------------- | ---------- | --- | ----------------- |
| Region Pinning for G1                       | 22         | 423 | Final             |
| ZGC: Generational Mode by Default           | 23         | 474 | Final             |
| Late Barrier Expansion for G1               | 24         | 475 | Final             |
| Ahead-of-Time Class Loading and Linking     | 24         | 483 | Final             |
| Synchronize Virtual Threads Without Pinning | 24         | 491 | Final             |
| Compact Object Headers                      | 25         | 519 | Final             |
| Ahead-of-Time Command-Line Ergonomics       | 25         | 514 | Final             |
| Ahead-of-Time Method Profiling              | 25         | 515 | Final             |
| Generational Shenandoah                     | 25         | 521 | Final             |

## 5. Monitoring and Diagnostics

Enhancements to Java Flight Recorder (JFR) and runtime observability that improve application monitoring and performance analysis.

| Feature                       | Introduced | JEP | Status in Java 25 |
| ----------------------------- | ---------- | --- | ----------------- |
| JFR Cooperative Sampling      | 25         | 518 | Final             |
| JFR Method Timing and Tracing | 25         | 520 | Final             |

## 6. Platform and Tooling

Platform and developer-tooling improvements that make Java development, documentation, application execution, and runtime management easier.

<table data-header-hidden><thead><tr><th width="329.5"></th><th></th><th width="108"></th><th></th></tr></thead><tbody><tr><td>Feature</td><td>Introduced</td><td>JEP</td><td>Status in Java 25</td></tr><tr><td>Markdown Documentation Comments</td><td>23</td><td>467</td><td>Final</td></tr></tbody></table>

#### Additional Platform Changes

The following changes are not new application-development features, but are important when upgrading existing applications to Java 25.

<table data-header-hidden><thead><tr><th width="379.5"></th><th width="106.5"></th><th width="73.5"></th><th></th></tr></thead><tbody><tr><td>Change</td><td>Introduced</td><td>JEP</td><td>Impact</td></tr><tr><td>Permanently Disable the Security Manager</td><td>24</td><td>486</td><td>Compatibility</td></tr><tr><td>Prepare to Restrict the Use of JNI</td><td>24</td><td>472</td><td>Runtime security</td></tr><tr><td>Warn upon Use of Memory-Access Methods in sun.misc.Unsafe</td><td>24</td><td>498</td><td>API migration</td></tr><tr><td>Remove the 32-bit x86 Port</td><td>25</td><td>503</td><td>Platform compatibility</td></tr></tbody></table>

## How to Use This Guide

Each feature listed above is documented in a dedicated page where applicable.

The feature documentation follows a consistent structure:

1. Overview and introduction.
2. Problem statement and limitations in earlier Java versions.
3. What's new and how the feature works.
4. Code examples and practical implementation.
5. Real-world use cases.
6. Benefits and limitations.
7. Compatibility and migration considerations.
8. Official references and related JEPs.

Features marked as Preview will have their Preview status clearly highlighted, including the required JVM/compiler configuration.

## References

* [Oracle – JDK 25 Release Notes](https://www.oracle.com/java/technologies/javase/25-relnote-issues.html)
* [Oracle – Java Language Updates, Release 25](https://docs.oracle.com/en/java/javase/25/language/index.html)
* [OpenJDK – JDK 25 Project](https://openjdk.org/projects/jdk/25/)
* [Java 25 – New Features Compared with Java 21](https://jcp.org/aboutJava/communityprocess/ec-public/materials/2025-10-03/2025-10-03-Java_25.pdf)

***

_This guide focuses on developer-relevant changes between Java 21 and Java 25. It is not intended to replace the complete JDK release notes or the Java SE specification._
