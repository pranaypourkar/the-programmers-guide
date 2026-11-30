# \[Preview] Primitive Types in Patterns, instanceof, and switch

**JEP:** 507\
**Status in Java 25:** Third Preview\
**Introduced:** Java 23 (Preview)\
**Java 25 status:** Preview — not a permanent language feature\
**Preview history:**

* Java 23 — JEP 455: First Preview
* Java 24 — JEP 488: Second Preview
* Java 25 — JEP 507: Third Preview
* Java 26 — JEP 530: Fourth Preview

> **Lifecycle update (November 2026):** Development of this feature has since been discontinued. The Java team announced that the proposed sixth preview would be withdrawn and that the feature would be removed from JDK 28. Treat the examples in this page as Java 25 preview syntax, not as a recommendation for long-term production code.

***

### 1. Overview

Java 25 extends pattern matching to support primitive types in more contexts.

Before this enhancement, pattern matching primarily operated on reference types. Primitive values such as `int`, `long`, `float`, and `double` could not be used in the same way with `instanceof` and pattern matching.

JEP 507 introduces the ability to:

1. Use primitive types in type patterns.
2. Use primitive types in record patterns.
3. Use primitive values as `switch` selectors.
4. Use primitive patterns in `switch` expressions and statements.
5. Test whether conversions between primitive types are safe using `instanceof`.
6. Restrict primitive pattern matches using `when` clauses.

The objective is to make pattern matching more consistent across primitive and reference types while preventing unsafe conversions from silently losing information.

### 2. Problem Statement

Java has traditionally required explicit casts when converting between primitive types.

Consider the following example:

```
int value = 100;

byte converted = (byte) value;
```

The cast is valid, but a narrowing conversion can silently lose information.

```
int value = 2345323;

byte converted = (byte) value;

System.out.println(converted); // 107
```

The original value cannot be represented by a `byte`, so the resulting value is different.

Before primitive pattern matching, developers had to perform explicit range checks or use other validation mechanisms before narrowing conversions.

Similarly, `instanceof` was primarily used to check reference-type compatibility:

```
Object value = "Java";

if (value instanceof String text) {
    System.out.println(text);
}
```

It could not be used to test primitive conversion compatibility.

JEP 507 extends these language constructs to primitive types and introduces rules to prevent unsafe conversions from being treated as successful pattern matches.

### 3. What's New in Java 25

#### 3.1 Primitive Types in Type Patterns

Java 25 allows primitive types to appear in type patterns.

Example:

```
float value = 1000.01f;

if (value instanceof float f) {
    System.out.println("Float: " + f);
}

if (value instanceof double d) {
    System.out.println("Double: " + d);
}

if (value instanceof int i) {
    System.out.println("Integer: " + i);
}
```

This demonstrates matching a primitive value against different primitive type patterns.

A successful match introduces a pattern variable of the target primitive type.

The conversions involved must satisfy the language's testing-conversion rules. A conversion that may lose information is not automatically accepted as a successful match.

For example, converting a `float` value to `double` is an exact widening conversion, while converting a fractional `float` value to `int` can lose information.

#### 3.2 Primitive Types with instanceof

The `instanceof` operator can now test whether a conversion between primitive types is safe.

Traditional reference-type check:

```
Object value = "Java";

if (value instanceof String text) {
    System.out.println(text);
}
```

Primitive conversion check:

```
int value = 100;

if (value instanceof byte converted) {
    System.out.println("Safe byte conversion: " + converted);
}
```

The pattern matches only when the conversion is safe for the actual value.

Consider a value outside the `byte` range:

```
int value = 2345323;

if (value instanceof byte converted) {
    System.out.println(converted);
} else {
    System.out.println("Value cannot be safely converted to byte");
}
```

The `byte` pattern does not match because the value cannot be represented without loss.

{% hint style="info" %}
A Java `byte` is a signed 8-bit integer with a range of -128 to 127
{% endhint %}

This avoids relying on a narrowing cast that silently changes the value.

**Important distinction:** A primitive type pattern does not simply check the declared type of a variable. It tests whether the value can be converted to the pattern type under the language's conversion rules.

#### 3.3 Primitive Values in switch Expressions and Statements

Java 25 extends the `switch` selector to support all primitive types:

* `byte`
* `short`
* `char`
* `int`
* `long`
* `float`
* `double`
* `boolean`

Previously, primitive `switch` selectors were restricted to a smaller set of integral types.

Example using a `long` selector:

```
long transactionAmount = 5000L;

String category = switch (transactionAmount) {
    case 1000L -> "SMALL";
    case 5000L -> "MEDIUM";
    case 10000L -> "LARGE";
    default -> "OTHER";
};

System.out.println(category);
```

Example using a `double` selector:

```
double rating = 4.5;

String description = switch (rating) {
    case 1.0 -> "Poor";
    case 2.0 -> "Below average";
    case 3.0 -> "Average";
    case 4.0 -> "Good";
    case 4.5 -> "Very good";
    case 5.0 -> "Excellent";
    default -> "Unrated";
};
```

The switch rules still apply. For example, duplicate or incompatible case labels are compile-time errors.

Floating-point values should be handled carefully. Exact constant matching is not a substitute for a range-based comparison when the input can contain arbitrary decimal values.

#### 3.4 Primitive Type Patterns in switch

Primitive type patterns can be used as case labels.

```
static String classify(float value) {
    return switch (value) {
        case 0f -> "Zero";
        case float f -> "Value: " + f;
    };
}
```

The `float f` pattern matches the remaining values that can be safely converted to `float`.

A primitive type pattern can also participate in a switch that uses another primitive selector type, provided the conversion rules permit it.

For example:

```
static String classify(float value) {
    return switch (value) {
        case double d -> "Exact widening to double: " + d;
    };
}
```

A `float` can be widened to `double` without losing information, so the conversion is unconditionally exact.

By contrast, a `float` selector cannot be safely converted to `int` for every possible value. A switch containing only `case int i` is therefore not exhaustive.

#### 3.5 Primitive Types in Record Patterns

Primitive patterns can also appear inside record patterns.

For example, consider a record containing a boxed numeric value:

```
record NumericValue(Integer value) {
}

static String describe(NumericValue numericValue) {
    return switch (numericValue) {
        case NumericValue(Integer value) ->
            "Integer value: " + value;

        default -> "Unknown value";
    };
}
```

A primitive pattern can also be used to match the component as a primitive value:

```
record NumericValue(Integer value) {
}

static String describe(NumericValue numericValue) {
    return switch (numericValue) {
        case NumericValue(int value) ->
            "Primitive int value: " + value;

        default -> "No matching value";
    };
}
```

```
record Point(Integer x, Double y, String label) {}

static String describe(Point point) {
    return switch (point) {
        // Matches only if x is non-null AND y is non-null and fits losslessly in a float
        case Point(int x, float y, String label) ->
            label + " at (" + x + ", " + y + ")";

        default -> "Invalid or precision-losing point";
    };
}
```

Here, the record pattern uses a primitive `int` pattern for the boxed `Integer` component.

The unboxing conversion must be possible. A `null` component does not match a primitive pattern because it cannot be unboxed to a primitive value.

This is useful when working with records that contain boxed values but where a particular processing path requires primitive values.

#### 3.6 Safe Casting Between Primitive Types

One of the more useful aspects of this feature is the ability to test conversion safety before performing a cast.

Traditional approach:

```
static Byte convertToByte(int value) {
    if (value >= Byte.MIN_VALUE && value <= Byte.MAX_VALUE) {
        return (byte) value;
    }

    return null;
}
```

With primitive patterns:

```
static Byte convertToByte(int value) {
    if (value instanceof byte converted) {
        return converted;
    }

    return null;
}
```

The second approach expresses the intent directly: convert the value only when the conversion is safe.

The pattern variable contains the converted value, so a separate cast is unnecessary.

This mechanism is particularly useful for avoiding accidental data loss in numeric conversions.

#### 3.7 Guarded Primitive Patterns with when

A `when` clause allows additional conditions to be applied after a pattern matches.

Example:

```
static String classify(double amount) {
    return switch (amount) {
        case double value when value < 0 ->
            "Negative amount";

        case double value when value == 0 ->
            "Zero amount";

        case double value when value <= 1000 ->
            "Small amount";

        case double value ->
            "Large amount";
    };
}
```

The pattern first matches the primitive value as a `double`. The `when` clause then evaluates the additional condition.

This allows range-based classification without a chain of `if-else` statements.

The final `case double value` handles values not matched by the preceding guarded cases.

<details>

<summary>When clause itself will not be removed but the When clause in Primitive Types will be. It is a permanent, finalized Java feature that has been part of the standard language since Java 21 (JEP 441).</summary>

What Stays vs. What Gets Removed

* Stays Permanently (`when` clause on Reference Types & Records):\
  Because `when` is part of finalized Pattern Matching for `switch` (Java 21), you can continue using `when` clauses with objects, wrapper types (`Double`, `Integer`), interfaces, and records in every Java release:

```java
// This remains 100% valid and permanent in Java
static String classify(Double amount) {
    return switch (amount) {
        case null -> "Null amount";
        case Double value when value < 0 -> "Negative amount";
        case Double value when value == 0 -> "Zero amount";
        case Double value when value <= 1000 -> "Small amount";
        case Double value -> "Large amount";
    };
}
```

* Removed in JDK 28 (`when` clause on Primitive Patterns):\
  On November 9, 2026, the OpenJDK team announced that Primitive Types in Patterns (previewed in JDK 23–27) is being withdrawn while Project Valhalla finalizes how numeric and value types work in Java. Because of this withdrawal, switching directly on primitive types like `double`, `float`, `long`, or `boolean`—or writing `case double value when ...`—will no longer compile in JDK 28 (even with `--enable-preview`)

</details>

### 4. How It Works

#### 4.1 Testing Conversion

Primitive pattern matching uses testing conversions to determine whether a value can be safely converted to the target primitive type.

A conversion is considered safe when it does not lose information or fail.

Examples:

| Conversion          | Safety                      |
| ------------------- | --------------------------- |
| `byte` to `int`     | Always exact                |
| `int` to `long`     | Always exact                |
| `float` to `double` | Always exact                |
| `int` to `byte`     | Depends on the actual value |
| `double` to `int`   | Not always exact            |
| `float` to `int`    | Not always exact            |

For a value-based conversion, the actual runtime value matters.

For example:

```
int value = 100;

if (value instanceof byte converted) {
    System.out.println(converted);
}
```

The value `100` can be represented by `byte`, so the pattern matches.

But:

```
int value = 1000;

if (value instanceof byte converted) {
    System.out.println(converted);
} else {
    System.out.println("Unsafe conversion");
}
```

The pattern does not match because `1000` is outside the range of `byte`.

#### 4.2 Pattern Matching and Conversion Safety in switch

The compiler also considers conversion safety when validating switch patterns.

Consider:

```
static String describe(float value) {
    return switch (value) {
        case int converted -> "Integer: " + converted;
    };
}
```

This is not exhaustive because not every `float` value can be converted safely to `int`.

A `float` can contain fractional values and values outside the range of `int`.

However, this is valid:

```
static String describe(float value) {
    return switch (value) {
        case double converted -> "Double: " + converted;
    };
}
```

Every `float` value can be widened to `double` exactly, so the pattern covers all possible selector values.

#### 4.3 Pattern Dominance

Switch patterns must follow dominance rules.

A pattern dominates another pattern when the earlier pattern already matches every value that the later pattern could match.

For example:

```
static String classify(float value) {
    return switch (value) {
        case int converted -> "Integer-compatible";
        case byte converted -> "Byte-compatible";
        default -> "Other";
    };
}
```

The compiler rejects the `byte` case because every value safely convertible to `byte` is also safely convertible to `int`.

Therefore, the earlier `int` pattern dominates the later `byte` pattern.

The ordering of patterns is important, just as it is with reference-type patterns.

### 5. Practical Use Cases

#### 5.1 Numeric Validation at API Boundaries

Backend APIs frequently receive numeric values that must be converted into smaller primitive types or constrained numeric representations.

For example, a value received as an `int` might need to fit into a `byte`.

```
static Byte validateAndConvert(int value) {
    if (value instanceof byte converted) {
        return converted;
    }

    throw new IllegalArgumentException(
        "Value is outside the supported byte range"
    );
}
```

This is a concise way to express safe narrowing conversion.

For actual API validation, consider whether the request contract should use a more appropriate type or explicit validation before conversion.

#### 5.2 Numeric Classification

Primitive patterns and guarded switch cases can simplify numeric classification.

```
static String classifyAmount(double amount) {
    return switch (amount) {
        case double value when value < 0 ->
            "INVALID";

        case double value when value == 0 ->
            "ZERO";

        case double value when value < 1000 ->
            "LOW";

        case double value ->
            "HIGH";
    };
}
```

This can be useful in isolated business-rule examples and numeric classification logic.

For financial calculations, use `BigDecimal` rather than `double` when decimal precision is required. This preview feature does not change floating-point precision characteristics.

#### 5.3 Data Transformation

When processing numeric data, primitive patterns can express safe conversions without separate range checks.

```
static Long convertToLong(int value) {
    if (value instanceof long converted) {
        return converted;
    }

    return null;
}
```

This particular conversion is always safe because widening from `int` to `long` is exact. It is primarily illustrative; ordinary assignment is simpler for this specific case.

### 6. Advantages

* **More consistent pattern matching:** Primitive and reference types can participate in similar pattern constructs.
* **Safer numeric conversions:** Conversion safety can be checked before a narrowing conversion.
* **Less manual validation:** Some range checks can be expressed directly through primitive patterns.
* **More expressive switch constructs:** All primitive types can be used as switch selectors.
* **Cleaner numeric classification:** Guarded patterns can make range-based classification easier to read.
* **Record pattern integration:** Primitive patterns can be nested inside record patterns.

### 7. Limitations and Considerations

#### 7.1 Preview Feature

JEP 507 is a preview feature in Java 25.

It is not part of the permanent Java language specification and may change or be removed in a future release.

Do not use it as a dependency in production systems without explicitly accepting preview-feature risks.

#### 7.2 Requires Preview Flags

Java 25 requires preview enablement during both compilation and execution.

Compilation:

```
javac --release 25 --enable-preview PrimitivePatterns.java
```

Execution:

```
java --enable-preview PrimitivePatterns
```

Running preview-feature code without the required flag results in an error.

#### 7.3 Numeric Precision Still Matters

Primitive patterns do not eliminate floating-point precision limitations.

For example, converting a `float` to `double` is exact with respect to the existing binary floating-point value, but it does not restore precision that may already have been lost when the original `float` was calculated.

For financial calculations, continue to use `BigDecimal` where decimal arithmetic and predictable rounding are required.

#### 7.4 Conversion Rules Must Be Understood

A pattern match does not mean that arbitrary numeric conversion is permitted.

The compiler and runtime enforce conversion-safety rules. Developers should understand the difference between:

* Exact widening conversions
* Value-dependent exact conversions
* Conversions that can lose information

#### 7.5 Production Adoption Risk

Preview features are not suitable for broad adoption in shared production libraries or services unless the organization explicitly accepts the compatibility and migration risks.

The subsequent decision to discontinue development of this feature makes that consideration particularly important.

### 8. Compatibility and Migration

#### Preview History

| Java Version | JEP     | Status         |
| ------------ | ------- | -------------- |
| Java 23      | JEP 455 | First Preview  |
| Java 24      | JEP 488 | Second Preview |
| Java 25      | JEP 507 | Third Preview  |
| Java 26      | JEP 530 | Fourth Preview |

#### Java 25 Configuration

For Maven projects, configure the compiler to use Java 25 and enable preview features.

Example using Maven Compiler Plugin:

```
<properties>
    <maven.compiler.release>25</maven.compiler.release>
</properties>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.14.1</version>
            <configuration>
                <release>25</release>
                <enablePreview>true</enablePreview>
            </configuration>
        </plugin>
    </plugins>
</build>
```

The test JVM must also be started with preview enabled. For example, when using Maven Surefire:

```
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.5.3</version>
    <configuration>
        <argLine>--enable-preview</argLine>
    </configuration>
</plugin>
```

Use plugin versions compatible with the Maven and JDK versions in your build environment.

#### Subsequent Lifecycle Change

In November 2026, the Java team announced that development of Primitive Types in Patterns, `instanceof`, and `switch` would cease.

The proposed sixth preview was withdrawn, and the feature is scheduled for removal from JDK 28.

Consequently:

* Do not assume the Java 25 preview syntax will become permanent.
* Do not introduce it into production code as a long-term language dependency.
* Prefer conventional validation, explicit conversions, and established switch constructs for portable code.
* Reassess any experimental usage before upgrading to future JDK releases.

### 9. Summary

JEP 507 extends Java pattern matching to primitive types and allows `instanceof` and `switch` to work with all primitive types.

Its key capabilities include:

* Primitive type patterns.
* Primitive patterns inside record patterns.
* Primitive selectors in switch statements and expressions.
* Safe conversion checks through `instanceof`.
* Guarded primitive patterns using `when`.

The feature demonstrates an interesting direction for Java's pattern-matching model. However, it remains a preview feature in Java 25, and its subsequent discontinuation means it should be treated as an experimental language capability rather than a future-proof production feature.

### 10. References

* [JEP 507 — Primitive Types in Patterns, instanceof, and switch (Third Preview)](https://openjdk.org/jeps/507)
* [JEP 455 — First Preview (Java 23)](https://openjdk.org/jeps/455)
* [JEP 488 — Second Preview (Java 24)](https://openjdk.org/jeps/488)
* [JEP 530 — Fourth Preview (Java 26)](https://openjdk.org/jeps/530)
* [Java SE 25 — Type Patterns](https://docs.oracle.com/en/java/javase/25/language/type-patterns.html)
* [Java SE 25 — Safe Casting with instanceof and switch](https://docs.oracle.com/en/java/javase/25/language/safe-casting-instanceof-switch.html)
* [Java SE 25 — Java Language Specification: Primitive Types in Patterns](https://docs.oracle.com/en/java/javase/25/docs/specs/primitive-types-in-patterns-instanceof-switch-jls.html)
* [Withdrawing the Primitive Patterns Preview Feature — November 2026](https://inside.java/2026/11/11/withdraw-primitive-patterns-preview/)
